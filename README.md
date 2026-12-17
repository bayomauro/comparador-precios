# 🛒 Comparador de Precios de Supermercados

Dashboard web para comparar precios de supermercados. Hoy trabaja con **Carrefour, Coto, Jumbo, MasOnline, Maxiconsumo y Día**, sobre un catálogo de más de **27.000 productos**.

Permite explorar productos, ver la brecha de precio entre comercios, armar un changuito y calcular cuánto conviene comprar en un solo lugar o dividiendo la compra.

## Funcionalidades

- Pantalla inicial de búsqueda: no carga artículos al abrir; el buscador es el elemento principal.
- Comparativa de precios por producto entre los 6 comercios.
- Cada tarjeta muestra toda la información del producto: marca, EAN, contenido, categoría, brecha, precio mínimo y máximo, ahorro potencial, desglose completo por comercio (precio de lista, descuento y diferencia vs. mínimo), fecha de actualización y botón para agregar al Changuito.
- Buscador por nombre, marca o EAN (múltiples palabras), con filtros por categoría y comercio, orden por relevancia, precio, brecha o fecha, y paginación con salto de página.
- Changuito persistente en `localStorage`.
- Compra dividida: asigna cada producto al comercio más barato y calcula el ahorro contra el mejor comercio con cobertura completa.
- Comparativa en un solo comercio: total por cadena y detalle de los productos del changuito que cada comercio no tiene.
- Importador de listas de compra pegadas como texto (admite `2x Leche`, EANs y listas en bloque); busca coincidencias contra Supabase, marca las dudosas para revisar y no autoselecciona resultados débiles.
- Listas por comercio copiables para compartir por WhatsApp.
- Diseño responsive: filtros colapsables en mobile, objetivos táctiles de 44px, foco visible, modales con foco atrapado y soporte de movimiento reducido.
- Datos en vivo desde Supabase, con estado de conexión, error visible y botón de reintento.

## Datos

La app consulta la tabla `public.precios_productos` de Supabase vía REST **solo cuando hace falta**:

- Al abrir, únicamente pide el total de filas, la última fecha de actualización y la lista de categorías (consulta liviana, cacheada 24 h en `localStorage`).
- Cada búsqueda/filtro se resuelve en el servidor con filtros de PostgREST, devolviendo como máximo 12 productos por página (`Prefer: count=exact` para el total). La búsqueda de texto usa `imatch` con una regex por token que acepta vocales con y sin tilde (`azucar` encuentra `Azúcar` y viceversa) y mantiene la ñ como letra distinta de la n.
- Los órdenes que dependen de valores calculados en el cliente (precio mínimo, brecha) o las búsquedas con texto traen hasta 400 coincidencias y ordenan en el navegador; si hay más, se avisa en pantalla y se invita a afinar la búsqueda.
- El Changuito refresca sus precios por ID y el importador consulta solo los productos candidatos de cada línea.

La URL y la `publishable key` están embebidas en `index.html` porque un sitio estático necesita acceso desde el cliente.

## ⚠️ Seguridad: dejá la tabla en solo lectura

Una `publishable key` es pública por diseño. **La seguridad depende de que el rol `anon` solo pueda leer.** Si RLS o los permisos quedan abiertos, cualquiera puede insertar, modificar o borrar precios.

Verificá en **Supabase → SQL Editor** y ejecutá:

```sql
-- 1) Quitar permisos de escritura al rol público
revoke insert, update, delete, truncate
  on public.precios_productos
  from anon, authenticated;

-- 2) Asegurar lectura pública
grant select on public.precios_productos to anon, authenticated;

-- 3) Activar RLS y dejar una única política de lectura
alter table public.precios_productos enable row level security;

drop policy if exists "Lectura publica" on public.precios_productos;
create policy "Lectura publica"
  on public.precios_productos
  for select
  to anon, authenticated
  using (true);
```

Para revisar si quedaron políticas de escritura:

```sql
select policyname, cmd, roles, qual, with_check
from pg_policies
where schemaname = 'public' and tablename = 'precios_productos';
```

> Si el mismo proyecto de Supabase tiene otras tablas expuestas (por ejemplo `precios_carnicerias`), aplicá el mismo criterio: `select` para `anon`, sin `insert`, `update` ni `delete`.

### ¿Y si yo cargo los productos con un INSERT?

Cerrar el rol `anon` **no afecta** las cargas que hagas desde:

- El **SQL Editor** o el **Table Editor** del dashboard de Supabase.
- Un script con la **secret key** (`sb_secret_...` o `service_role`), que se saltea RLS.
- Una conexión directa a Postgres con un usuario propio.

Solo bloquea a quien intente escribir usando la `publishable key` pública, que es justamente lo que hay que evitar.

Para las cargas automáticas usá una credencial de escritura separada y nunca la pongas en `index.html` ni la subas al repo:

```python
import os
from supabase import create_client

sb = create_client(
    os.environ["SUPABASE_URL"],
    os.environ["SUPABASE_SECRET_KEY"],  # sb_secret_... / service_role
)
sb.table("precios_productos").insert(rows).execute()
```

```bash
# .env (agregalo a .gitignore)
SUPABASE_URL=https://nukgdztrgvystsinjbdr.supabase.co
SUPABASE_SECRET_KEY=sb_secret_...
```

Si la carga corre en GitHub Actions, guardá la secret key en **Settings → Secrets and variables → Actions** y usala como `${{ secrets.SUPABASE_SECRET_KEY }}`.

## Correr localmente

No necesita build. Alcanza con servir la carpeta:

```bash
python3 -m http.server 8000
```

Y abrir <http://localhost:8000>.

## Publicar en GitHub Pages

1. Subí el repo a GitHub.
2. Andá a **Settings → Pages**.
3. En *Build and deployment* elegí **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
4. Guardá y esperá unos minutos: queda publicado en `https://<usuario>.github.io/<repo>/`.

## Estructura

```
.
├── index.html    # Toda la aplicación (HTML + Tailwind + JS)
├── favicon.svg
└── README.md
```

## Notas técnicas

- Tailwind CSS, Supabase JS y Lucide se cargan desde CDN con **versiones fijas** para evitar rupturas por actualizaciones automáticas.
- La búsqueda de texto se hace contra Supabase con `imatch` (regex case-insensitive): cada token se expande a una regex que acepta vocales con y sin tilde, así que `azucar` y `azúcar` devuelven los mismos resultados. La ñ no se equipara a la n. El orden por relevancia normaliza acentos en el cliente.
- Los datos se escapan antes de insertarse en el DOM.
- `localStorage` guarda el changuito (se refresca por ID al cargar) y la lista de categorías.
- Los productos con brecha mayor a 999% se muestran como `>999%` para no romper el diseño.

## Próximos pasos

- Evaluar un índice/columna normalizada (sin acentos) en Supabase para que la búsqueda no dependa de regex y sea más rápida con el catálogo creciendo.
- Evaluar una vista o RPC con `min_precio`, `max_precio` y brecha para ordenar por precio en el servidor sin límite de 400 resultados.
- Compilar Tailwind en un CSS propio en lugar de usar el Play CDN.
- Sumar tests para el parser del importador de listas.

# 🛒 Comparador de Precios de Supermercados

Dashboard web para comparar precios de supermercados. Hoy trabaja con **Carrefour, Coto, Jumbo, MasOnline, Maxiconsumo y Día**, sobre un catálogo de más de **27.000 productos**.

Permite explorar productos, ver la brecha de precio entre comercios, armar un changuito y calcular cuánto conviene comprar en un solo lugar o dividiendo la compra.

## Funcionalidades

- Comparativa de precios por producto entre los 6 comercios.
- Ranking de comercios por cantidad de "victorias" (producto más barato).
- Auditoría de datos: alertas de productos con brechas extremas (>150%).
- Buscador por nombre, marca o EAN, con filtros por categoría y comercio, orden por relevancia y paginación con salto de página.
- Changuito persistente en `localStorage`.
- Compra dividida: asigna cada producto al comercio más barato y calcula el ahorro contra el mejor comercio con cobertura completa.
- Importador de listas de compra pegadas como texto (admite `2x Leche`, EANs y listas en bloque); marca las coincidencias dudosas para revisar y no autoselecciona resultados débiles.
- Listas por comercio copiables para compartir por WhatsApp.
- Diseño responsive: filtros colapsables y KPIs compactos en mobile, objetivos táctiles de 44px, foco visible, modales con foco atrapado y soporte de movimiento reducido.
- Datos en vivo desde Supabase, con barra de progreso, error visible y botón de reintento.

## Datos

La app consulta la tabla `public.precios_productos` de Supabase vía REST y descarga el catálogo completo en lotes de 1.000 filas.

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
- El catálogo se descarga completo (27k filas) para poder calcular ranking, brechas y comparaciones en el cliente.
- Los datos se escapan antes de insertarse en el DOM.
- `localStorage` guarda el changuito y se refresca contra el catálogo al cargar.

## Próximos pasos

- Paginar y filtrar en el servidor para no descargar todo el catálogo en cada visita.
- Compilar Tailwind en un CSS propio en lugar de usar el Play CDN.
- Mejorar la relevancia del buscador (hoy "leche" también trae "dulce de leche").
- Sumar tests para el parser del importador de listas.

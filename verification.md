# Verificaciones

## Fase 1: 

### Mapeo: estructura, servicios y entry points
**Estructura:**

- ❌ "Es un repositorio de aplicación web full-stack" -> Se trata de un Monorepo en el que conviven backend y frontend.
- ✅ Directorios del proyecto referenciados con sus rutas -> ❌ falta por referenciar backend/tests

**Servicios**
- ✅ `frontend`: declarado con mismo nombre y referenciando a la misma ruta en docker-compose.yml ->  ✅ Puerto 5173
- ✅ `backend`: declarado con mismo nombre y referenciando a la misma ruta en docker-compose.yml -> ✅ Puerto 8000 -> ❌ No hace referencia al puerto 5678 referenciado en el docker-compose .yml

**Entry points**
- ✅ `frontend`: `frontend/src/main.tsx` -> monta la aplicación de React y carga App.tsx
- ✅ `backend`: `backend/app/main.py` -> crea la aplicación de FastAPI e incluye el router

### Resumen y verificación
**Frontend**
- ✅ Frontend — propósito: presenta un dashboard de métricas de ingresos y gastos con indicadores clave y gráficos mensuales, dirigido a personas que necesitan consultar esas métricas financieras; el público concreto no está especificado. frontend/src/App.tsx -> ✅ No especifica para quien pero si dice dashboard de metricas ejecutivas
- ✅ Frontend — petición de datos: al cargar, solicita GET /api/metrics y muestra un mensaje si la petición falla. App.tsx -> ✅ Todo configurado en frontend/src/App.tsx mediante peticion fetch a la ruta indicada.
- ✅ Frontend — cálculo: con los movimientos recibidos calcula ingresos, gastos, beneficio, margen y datos agrupados por mes. frontend/src/lib/financial-utils.ts
- ✅ Frontend — presentación: muestra ingresos, gastos, beneficio y margen en tarjetas KPI. frontend/src/components/dashboard/kpi-row.tsx -> ✅ No especifica que cada una de las kpi-card.tsx son componentes que componen a kpi-rows.tsx
- ✅ Frontend — presentación: representa ingresos y gastos mensuales en un gráfico de líneas. frontend/src/components/dashboard/income-outcome-chart.tsx -> ❌ Omite que la fecha reflejada en el dashboard es Full year 2024, los datos que se devuelven de la API son diciembre de 2025 a noviembre de 2026, no es un año completo (Full year), ya que no cuenta el mes que esta en curso si no que cuenta con su referencia del año anterior. El rotulo del año se encuentra en frontend/src/components/dashboard/dashboard-header.tsx hardcodeado, mientras que el año se aporta desde def _year_for_month en routes.py.
- ✅ Frontend — conexión: Vite redirige las solicitudes /api al servicio backend en el puerto 8000. frontend/vite.config.ts -> ✅ Comprobado en el archivo que se cita con referencia en la linea 13.
- ❌ Omite que el archivo mock-data.ts en frontend/src/lib/mock-data.ts, es código muerto que no se utiliza en el proyecto y puede crear confusión si alguien edita esperando cambios en el codigo

**Backend**
- ✅ Backend — datos: el endpoint /api/metrics genera movimientos financieros de ejemplo con semilla 42; el origen de esos datos es simulado, no una fuente externa. backend/app/routes.py -> ✅ La mock data viene generada por generate_mock_movements, ❌ Omite que son 9 endpoints todos get aunque el frontend solo utiliza 1 /api/metrics
- ✅ Backend — respuesta: el endpoint /api/metrics devuelve una lista de movimientos financieros. backend/app/routes.py -> ❌ Los devuelve pero omite que no es un año completo y que el mes en curso como año actual sino como el año anterior.
- ✅ Backend — aplicación: crea la instancia FastAPI e incorpora el router con los endpoints. backend/app/main.py -> Comprobado que se crea la instancia y se incorpora el router.

**Ejecucion**
- ✅ Ejecución — servicios: Docker Compose declara frontend y backend, y publica sus puertos 5173 y 8000, además del puerto de depuración 5678 para backend. docker-compose.yml -> Comprobado el docker-compose.yml y coincide con la informacion proporcionada
- ✅ Ejecución — comando: el README indica iniciar ambos servicios con docker compose up --build. README.md -> El escueto readme del proyecto indica el comando y a sido probado.
- ✅ Ejecución — procesos: el contenedor frontend ejecuta Vite en el puerto 5173 y el backend ejecuta Uvicorn en el puerto 8000 con recarga y debugpy escuchando en 5678. frontend/Dockerfile, backend/Dockerfile ✅

Revisadas: 7. Confirmadas: 5. Discutidas en parte: 2.
Las dos eran del periodo: que no llegaba a 12 meses de 2026, y que el mes en curso sí tiene datos, pero con el año anterior.
Qué hice: comprobarlo en backend/app/routes.py y corregir las dos.
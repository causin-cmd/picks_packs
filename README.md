# Picks & Packs · Bodegas eDarkstore

Dashboard de productividad de picking y packing para los equipos de bodega, con datos de la
API de ShipHero. Se actualiza solo con el cron de GitHub Actions (programado cada hora, pero GitHub
lo corre en la práctica 1-2 veces al día, a cualquier hora; cada corrida actualiza). Con GitHub
Actions: no depende de Claude ni de un PC prendido.

## Links

- Dashboard: https://causin-cmd.github.io/picks_packs/
- Pantalla de una bodega (sin filtros, letra grande):
  `https://causin-cmd.github.io/picks_packs/?modo=hoy&bodega=Las%20Parcelas&tv=1`
- Parámetros: `modo` = hoy | ayer | semana | mes · `bodega` = nombre(s) separados por coma ·
  `empresa` = propios | zubale · `tv=1`. La página recarga los datos cada 5 minutos.

## Reglas

`productividad_calc.py` es una copia del módulo del dashboard CPO D2C (Productividad
Producción) con UNA diferencia: aquí los packs se cuentan por pedido (order_id distintos por
turno; un pedido despachado en varias cajas cuenta una vez), y en el CPO por bulto. Desde el
4-dic-2026, a pedido de operaciones; el histórico oct–dic se recalculó con esa regla.
Todo lo demás (picks, sesiones, horas, turnos) es idéntico: si cambia allá, copiar el
archivo de nuevo y volver a aplicar ese cambio.

## Piezas

- `pp_update.py` — baja picks/packs de ShipHero, calcula y reemplaza en `data/data.json`
  los turnos desde ayer (o desde la última corrida, si quedó atrás) hasta hoy. Guarda el mes
  actual y los dos anteriores, más el avance por hora de cada día (gráfico de un día suelto;
  sep–oct rellenado desde la caché del CPO, sin los días donde la caché no cuadra con la tabla).
- `index.html` — la página (estática, lee `data/data.json`).
- `.github/workflows/update.yml` — cron horario (copia de referencia: `workflow_update.yml`). Ejecutar a mano: pestaña Actions →
  "Actualizar picks y packs" → Run workflow (para tener datos al minuto).
- Secrets del repo: `SHIPHERO_USERNAME`, `SHIPHERO_PASSWORD`. Si se cambia la clave de
  ShipHero, actualizarla en Settings → Secrets and variables → Actions.

En el PC: `python pp_update.py --force` (usa las credenciales del keyring del CPO).

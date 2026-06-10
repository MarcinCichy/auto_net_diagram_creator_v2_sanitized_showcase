# Auto Net Diagram Creator v2

Projekt R&D dla nowego silnika generowania diagramow sieciowych.

Cel:
- nie naruszac dzialajacego projektu v1,
- poprawic czytelnosc i wydajnosc,
- zachowac wymaganie port->port i kolorowanie statusu portow.

## Status
Szkielet projektu gotowy. Dostepne:
- wejscie z `connections.json` v1,
- layout Graphviz (gdy dostepny) + fallback warstwowy,
- renderer SVG z portami i kolorami statusu,
- opcjonalny eksport Draw.io,
- benchmark i metryka przeciec linii.

## Szybki start
```bash
cd auto_net_diagram_creator_v2
$env:PYTHONPATH = "src"
python -m andc_v2.cli --output-svg out.svg --mode overview --print-stats
```

Z eksportem Draw.io:
```bash
python -m andc_v2.cli --connections-json ..\connections.json --output-svg out.svg --output-drawio out.drawio --mode detailed
```

Live z wielu zrodel plus snapshot debugowy:
```bash
python -m andc_v2.cli --source librenms --source snmp --source cli --source inventory --env-file ..\.env --ip-list ..\ip_list.txt --include-all-ports --include-unresolved --write-snapshot topology_snapshot.json --output-svg out_live.svg --output-drawio out_live.drawio --mode detailed --print-stats
```

Benchmark:
```bash
python -m andc_v2.benchmark --connections-json ..\connections.json --output benchmark_report.json
```

## Struktura
- `src/andc_v2/discovery` - adapter danych i filtrowanie topologii
- `src/andc_v2/collectors` - collectory live (LibreNMS, SNMP, CLI, inventory)
- `src/andc_v2/fusion` - inferencja ról i logika scalania
- `src/andc_v2/layout` - layout topologii (Graphviz/fallback)
- `src/andc_v2/renderers` - renderery SVG i Draw.io
- `src/andc_v2/services/topology_builder.py` - budowanie topologii z wielu zrodel
- `src/andc_v2/utils/metrics.py` - metryki czytelnosci (crossings)
- `role_rules.yaml` - reguly przypisywania roli `core/dist/access/endpoint`
- `docs/runtime_notes.md` - bezpieczne notatki runtime i deploymentu

JSON jest teraz artefaktem runtime albo snapshotem do debugowania.



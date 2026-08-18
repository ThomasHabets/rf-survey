# rf-survey

RustRadio based RF survey tool.

<https://github.com/ThomasHabets/rf-survey>

## Example use

```
rf-survey --summarize -o power-5GHz.txt --start-frequency 5.15G --stop-frequency 5.895G
[ wait a few minutes and press Ctrl-C ]
gnuplot -e 'survey_data="power-5GHz.txt"' band.plot
```

And then inspect `wifi-db.png` and `wifi-power.png`.

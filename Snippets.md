`import locale`

`locale.setlocale(locale.LC_NUMERIC, 'en_US.UTF-8')`

`print(locale.format('%.2f', sum(final_preds)[0].astype(float), True))`

#### Executar Tests Unitários

Execute: ``make test``

Opcionalmente pode executar os tests utilizando o script manager.py, mas previamente certifiquese que a variável de ambiente OPAC_CONFIG seja defina como: ``config.testing``.

```
OPAC_CONFIG="config.testing"
python manager.py test
```
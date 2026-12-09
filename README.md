# pipeline-python

Projeto da aula de pipeline no GitHub Actions: calculadora em Python com testes (pytest) e geração de pacote (.whl e .tar.gz) como artefato.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
pytest -v
python -m calculadora.cli somar 2 3
```

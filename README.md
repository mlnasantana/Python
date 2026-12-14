# CCO Explorer — Matemática Discreta II (BCC102)

Programa desenvolvido para análise estrutural, combinatória, algébrica e modular de redes vasculares tridimensionais geradas pelo método Constrained Constructive Optimization (CCO).

## Requisitos e Linguagem
- **Linguagem:** Python 3.8 ou superior
- **Dependências:** Apenas bibliotecas padrão do Python (`argparse`, `csv`, `math`, `os`, `statistics`). Nenhuma instalação externa é necessária.

## Como Executar
No terminal, dentro da pasta do projeto, execute passando o diretório onde estão os arquivos `.vtk`:

```bash
python3 cco_explorer.py --entrada dados_modelos3D/ --saida resultados_cco/

# O Radar das Emendas Parlamentares de Pernambuco

Infográfico interativo desenvolvido por **Cynara Maíra** com auxílio de inteligência artificial para o portal **jamildo.com**.

![Prévia de O Radar das Emendas Parlamentares de Pernambuco](./preview.png)

## Para que serve
Permite acompanhar em tempo real as emendas parlamentares estaduais indicadas pelos deputados da Alepe, o dinheiro efetivamente liberado e pago aos municípios e os registros com impedimento técnico.

## O que o leitor encontra e consegue fazer
Usa um painel com fotos dos deputados da Alepe extraídas da própria casa legislativa para mostrar as emendas indicadas, os últimos repasses e os bloqueios técnicos (com anel de progresso do percentual total pago e indicadores de emendas, valores indicados, pagos, bloqueios e alterações do dia). O usuário pode buscar por deputado, cidade ou objeto, usar atalhos rápidos (`Todas`, `PIX direto`, `100% pagas`, `Mudaram hoje` e `Com impedimento`), filtrar por deputado autor, cidade/destino, modalidade e status de execução, ordenar por maior valor e abrir as visões `Deputados`, `Cidades`, `Modalidades` e `Como Usar` para ver quem mais destinou recursos e checar impedimentos.

## Acesso online
- **Visualização interativa (GitHub Pages):** https://cynaramaira.github.io/emendaspernambuco/

## Onde foi usado no jamildo.com
Identificado em **2 matérias** do portal (da mais recente para a mais antiga):
- [Comissão da Alepe aprova reserva de 10% das emendas de Saúde para pessoas neurodivergentes](https://jamildo.com/saude-publica/comissao-da-alepe-aprova-reserva-de-10-das-emendas-de-saude-para-pessoas-neurodivergentes.html) (2026-11-18)
- [Emendas parlamentares: veja os deputados estaduais que mais indicaram em 2026, tópicos e cidades mais agraciadas](https://jamildo.com/economia/emendas-parlamentares-veja-os-deputados-estaduais-que-mais-indicaram-em-2026-topicos-e-cidades-mais-agraciadas.html) (2026-11-17)

## Como funciona por baixo dos panos
Combina a interface estática em `index.html` com um robô diário de ETL (`etl_emendas.py` + `.github/workflows/atualizar_emendas.yml`). Todos os dias, o GitHub Actions consulta dinamicamente a API CKAN do Portal de Dados Abertos de Pernambuco (`dados.pe.gov.br`), baixa os CSVs oficiais de PIX, Execução Direta e Convênios (GTV), consolida múltiplos empenhos em `dados_emendas.json` e sinaliza o que mudou no dia.

- **Tecnologias detectadas:** HTML5, CSS3 e JavaScript puro.
- **Arquivos principais:** `.github/workflows/atualizar_emendas.yml`, `.nojekyll`, `LICENSE`, `dados_emendas.json`, `etl_emendas.py`, `index.html`.

## Fonte dos dados
- Portal de Dados Abertos de Pernambuco / Alepe / Seplag (dataset `emendasparlamentaresestaduais`).

---

> **Nota de transparência e automação:** O código deste repositório foi desenvolvido com auxílio de inteligência artificial como apoio à produção jornalística. Este `README.md` (incluindo a captura da prévia visual e o cruzamento com as matérias publicadas) foi gerado e padronizado de forma automatizada com o **Antigravity** a partir da leitura dos arquivos reais do repositório.

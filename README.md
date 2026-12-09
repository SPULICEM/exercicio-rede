# Laboratório de SNA

Plataforma web para explorar métricas de análise de redes sociais (SNA) numa rede real de colaboração entre 161 organizações brasileiras de governo, academia, empresas, sociedade civil e mídia (arquivo `mutual_colab_BR_15_01_20.xlsx`). A plataforma também gera uma rede sintética de teste.

Termos sublinhados mostram uma explicação ao passar o mouse, e o botão "Baixar guia das métricas" baixa o guia em Word.

Tudo roda no navegador, num único arquivo `index.html`. Não há servidor, build nem dependências: a única coisa carregada de fora é a fonte Literata, do Google Fonts.

## O que a plataforma faz

- **Painel e filtros:** tipologia, setor, região, intensidade mínima do laço e ocultar isolados. Os filtros valem para o grafo e para todas as abas.
- **Análise de rede:** densidade, grau médio, diâmetro, caminho médio, clustering, transitividade, componentes, assortatividade por grau e por tipo, índice E-I, matriz de mistura entre tipologias e distribuição de grau.
- **Métricas de atores:** grau, força, intermediação, proximidade, eigenvector e clustering local, com ranking, tabela ordenável e ficha de cada ator.
- **Comunidades:** algoritmo de Louvain com resolução ajustável e comparação da modularidade com as partições por tipologia, setor e região.
- **Buracos estruturais:** constraint, tamanho efetivo, eficiência e hierarquia de Burt, identificação de brokers e papéis de intermediação de Gould e Fernandez.
- **Inferencial (ERGM):** testa se tipologia ou região preveem a formação de laços, com comparação de modelos (AIC, BIC, razão de verossimilhança), termo opcional GWESP estimado por MCMC e simulação para qualidade de ajuste (GOF).
- **Limiar de resiliência:** retira atores por falha aleatória ou ataque dirigido (grau, intermediação, brokers ou uma tipologia) e mostra em que ponto a rede se fragmenta, com limiar crítico ajustável e índice de robustez.
- **Inferencial temporal (TERGM):** simula novas ondas da rede para os mesmos atores e estima um TERGM por MPLE agrupada com bootstrap (estilo btergm), com termos de memória, transitividade defasada e tendência temporal.
- **Dados:** baixar ou copiar CSV e JSON, gerar uma nova rede a partir de uma semente e carregar dados próprios.

A descrição de cada métrica, com fórmulas e interpretação, está em [docs/metricas.md](docs/metricas.md). Há também uma versão em Word: [docs/descricao-metricas-sna.docx](docs/descricao-metricas-sna.docx).

## Estrutura

```
index.html                     a plataforma (HTML, CSS e JavaScript num só arquivo)
dados/atores.csv               atores reais: id, tipo, respondente
dados/lacos.csv                laços: source, target, weight (1 = citação de um lado, 2 = recíproca)
dados/rede.json                rede real em JSON (mesmo formato aceito pela importação)
docs/metricas.md               descrição das análises e métricas
docs/descricao-metricas-sna.docx
.nojekyll                      faz o GitHub Pages servir os arquivos como estão
```

## Rodar localmente

Abra o `index.html` direto no navegador (duplo clique). Se preferir um servidor local:

```bash
python3 -m http.server 8000
# depois acesse http://localhost:8000
```

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `laboratorio-sna`).
2. Envie os arquivos desta pasta:

   ```bash
   git init
   git add .
   git commit -m "Laboratório de SNA"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/laboratorio-sna.git
   git push -u origin main
   ```

   Também dá para enviar sem linha de comando: no repositório vazio, use "uploading an existing file" e arraste o conteúdo da pasta.
3. No repositório, vá em **Settings > Pages**. Em "Build and deployment", escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`, e salve.
4. Depois de um ou dois minutos, a página fica disponível em `https://SEU-USUARIO.github.io/laboratorio-sna/`.

Em repositórios privados, o GitHub Pages só está disponível em alguns planos pagos. Em repositórios públicos, funciona em qualquer plano.

## Usar seus próprios dados

Na aba **Dados**, abra "Usar seus próprios dados" e cole um JSON neste formato:

```json
{
  "nodes": [{"id": "A1", "nome": "Organização A", "tipo": "National", "setor": "Saúde", "regiao": "—"}],
  "edges": [{"source": "A1", "target": "B2", "weight": 2}]
}
```

O campo `tipo` pode ter até 8 valores diferentes. O peso é arredondado para um inteiro de 1 ou mais. Laços repetidos, laços de um ator com ele mesmo e laços com IDs desconhecidos são descartados.

## Notas de método

- Os laços são tratados como recíprocos (sem direção).
- Caminhos, intermediação, proximidade, eigenvector e clustering ignoram o peso. Força, Louvain e as medidas de Burt podem usar o peso, conforme a opção escolhida.
- Os valores foram conferidos com a biblioteca NetworkX (Python) na amostra padrão. Os ERGM sem GWESP e a MPLE agrupada do TERGM foram conferidos com a regressão logística do statsmodels.
- Os nomes dos cinco grupos foram inferidos a partir dos códigos 1 a 5 da planilha. Só 61 organizações responderam ao questionário; as demais aparecem apenas quando citadas.
- A rede sintética de teste é gerada com semente fixa e não representa organizações reais.

## Licença

MIT. Veja [LICENSE](LICENSE).

# Novidades Hiperdados ERP

Página interativa com tudo o que entrou no Hiperdados ERP, mês a mês: novos módulos, novidades, melhorias e correções. Publicada em https://hiperdadoserpnov.netlify.app/ (o Netlify publica a cada commit na `main`).

## Como navegar
- **Capa** com os números animados (clique num número para filtrar por tipo).
- **Carrossel** dos novos módulos e faixa com os destaques do mês mais recente.
- **5 formas de ver**: Cards, Linha do tempo, Módulos, Mapa (calor módulo × mês) e Lista ordenável.
- Filtros por módulo, tipo, período e palavra; **Salvos** (estrela) e **Novo pra você** (o que entrou desde a última visita), guardados no navegador.
- **Busca rápida** com Ctrl K ou `/`; **Me surpreenda** (dado) abre uma novidade ao acaso.
- **Detalhe** em gaveta lateral, com ← → para navegar e link direto (`#/novidade/<id>`).
- **Modo apresentação**: resumo em tela cheia que passa sozinho, bom para reunião ou para o cliente.
- Tema claro e escuro.

## Como adicionar novidades
Todo o conteúdo fica em `dados.js`. Copie um bloco, ajuste os campos e faça o commit:

| campo | o que é |
|---|---|
| `id` | identificador único, sem acento e com hífens (vira o link) |
| `titulo`, `resumo` | título e frase curta do card |
| `mes`, `ano` | mês (1–12) e ano |
| `modulo` | Recebíveis, Pagamentos, Fiscal, Comercial, Locação, Suprimentos, Obras, Segurança, Financeiro, Contabilidade, Cadastros e integrações ou Geral |
| `tipo` | Novo módulo, Novo, Melhoria, Correção ou Em testes |
| `caminho` | onde fica no sistema (opcional) |
| `html` | texto completo (`<p>`, `<ul><li>`, `<ol><li>`, `<h4>`, `<h5>`, `<strong>`) |
| `tags` | ex.: `["Portal do Cliente"]` para aparecer também nesse filtro |

Atualize também `NOVIDADES_META.atualizado` e o texto de `destaque`.

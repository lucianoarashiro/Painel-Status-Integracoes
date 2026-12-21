# Painel de integrações

Painel para acompanhar e cadastrar as integrações do projeto: fornecedores, integrações e pendências.

## O que tem nesta pasta

- `index.html`: o painel inteiro, num arquivo só.
- `dados/fornecedores.json`, `dados/integracoes.json` e `dados/pendencias.json`: os dados iniciais.

## Como usar

**Abrindo direto no computador:** dê dois cliques no `index.html`. Por segurança, os navegadores não deixam uma página aberta assim ler os arquivos da pasta `dados`. Por isso o painel começa com os dados de exemplo que já vêm dentro dele. Para usar os seus dados, clique em **Importar JSON** no menu e escolha os três arquivos.

**Hospedando (Vercel, GitHub Pages, servidor da empresa):** suba a pasta inteira. No primeiro acesso, o painel carrega os três arquivos da pasta `dados`.

## Onde os dados ficam

- Tudo o que você cadastra ou muda no painel fica salvo **no navegador de quem está usando**. Outro computador, outro navegador ou outra pessoa não vê essas mudanças.
- Para guardar uma cópia ou levar os dados para outro lugar, use **Exportar os 3 JSON**. Para carregar, use **Importar JSON**. A importação substitui a lista correspondente.
- Se você limpar os dados do navegador, o painel volta aos dados da pasta `dados` (ou ao exemplo). Exporte com frequência.

## Formato dos arquivos

- **fornecedores.json:** `id`, `nome`, `categoria`, `time`, `sprintInicio`, `sprintFim`
- **integracoes.json:** `id`, `fornecedor` (o nome do fornecedor), `processo`, `status`, `automacao`, `direcao`, `tecnologia`, `horasEstimadas`, `horasRealizadas`, `etapaMaxima`, `retrabalho`, `horasRetrabalho`, `historico`
- **pendencias.json:** `id`, `integracao` (o ID da integração), `pendencia`, `comQuem`, `prazo` (AAAA-MM-DD), `status` (Aberta ou Resolvida), `abertaEm`, `resolvidaEm`

O `status` da integração precisa ser uma das 11 etapas: Aguardando documentação, Aguardando credenciais de acesso, Criando proxy, Criando especificação, Validando especificação / estimativa, Em desenvolvimento, Em testes unitários, Em validação tech, Em validação área, Aguardando signoff, Concluído.

# Forge Project — receitas do Hub e do txAdmin

- `forge-legacy-txadmin.yaml`: instalação direta da base padrão pelo Server Deployer do txAdmin.
- `forge-main.yaml`: configura a base e inclui o SQL padrão e os CFGs. Os arquivos em `files/` são as fontes legíveis desses conteúdos.
- `scripts.yaml`: catálogo de 52 scripts padrão, com 3 recursos CFX em `recipeResources`. O Forge Boss faz parte da seleção padrão e tem uma release estável com ZIP público. A instalação Completa exige esse pacote. A Custom mantém os obrigatórios e instala os opcionais selecionados e suas dependências. O Hub 1.1.3 fixa tag e SHA-256 dos recursos acoplados ao boot. O oxmysql oficial e os demais recursos usam a última release estável.
- `story.yaml`: catálogo separado da loja. Contém os dez scripts opcionais da Loja, incluindo dois itens de apoiadores em repositórios privados. Os itens não entram na instalação padrão.
- `forge-main-example.yaml` no Hub acompanha o conteúdo da receita atual; não deve manter dependências antigas.
- `releases.lock.json`: registro das publicações conferidas, para revisão e geração dos catálogos.

Não instalar `qbx_core` ou `ox_lib` separados. As compatibilidades são fornecidas pelo PR Bridge. Os scripts de desenvolvimento da pasta `[Scripts-para-remover]` não fazem parte da receita.

O `oxmysql` vem da release oficial. Os três recursos padrão CFX vêm de `citizenfx/cfx-server-data`, com commit completo registrado; são a única exceção controlada à exigência de pacotes de release. Não é feito clone de scripts Forge nem compilação no computador do cliente.

O SQL incluído é o arquivo `resources/Docs/database.sql`, SHA-256 `e79f3af11240197a9ccff9d1cbef3fa1305a95dbfa5edb9ce12823509be3d654`, com a tabela bans incluida para instalacoes novas. Os modelos usam os dados do proprietário informados no Hub. O instalador cria os vínculos ACE para os identificadores Discord, Cfx.re e Rockstar fornecidos e válidos. A chave de hospedagem Cfx.re fica no campo de licença do servidor.

Para gerar e conferir as cópias, execute a partir do código do Hub (Forge-Installer), não do clone isolado de receitas:

    node scripts/build-forge-recipes.mjs
    node scripts/validate-forge-recipes.mjs

A Loja consulta `story.yaml` e também pode exibir recursos padrão de `scripts.yaml` para gerenciar suas versões. Em `scripts`, inclua `id` único, `name`, `slug` e `repoUrl` do GitHub por recurso. A ficha também exibe `description`, `category`, `author`, `verifiedVersion` (ou `version`), `directory` e `tags` quando declarados. Revise a compatibilidade e a release antes de cadastrar o item.

O Hub lê `forge-main.yaml` e `scripts.yaml` do repositório oficial no GitHub. Atualizar o clone local não publica esses arquivos: revisar e publicar as alterações em `Framework-Forge/txadmin-recipe` antes do teste de download pelo aplicativo. As cópias em `public/recipes/` acompanham a distribuição e a documentação; não são um desvio silencioso para arquivos locais quando o GitHub falha.

## Instalar diretamente no txAdmin

Inicie o FXServer Legacy com o txAdmin. No assistente, escolha **Remote URL Template** e informe a [URL direta da receita Forge Legacy](https://raw.githubusercontent.com/Framework-Forge/txadmin-recipe/main/forge-legacy-txadmin.yaml). Use uma pasta nova e um banco MySQL ou MariaDB vazio.

O assistente solicita a chave de hospedagem Cfx.re e os dados do banco. Ele preenche nome do servidor, conexão SQL, endpoints, slots e vínculos do administrador principal. A receita aplica o SQL padrão, instala os recursos públicos e grava os arquivos CFG com a mesma ordem de inicialização da base padrão do Hub.

Após instalar, personalize idioma e mensagens em `server.cfg`, `pr_bridge.cfg` e `forge_core.cfg`. Se quiser adicionar outros administradores do jogo, use os exemplos comentados em `permissions.cfg` com os identificadores reais. Os complementos da Loja são instalados separadamente.

O `forge-main.yaml` continua sendo a receita do Hub e usa o catálogo `scripts.yaml`.

O Forge Project 1.1.3 preserva a ordem da receita quando as dependências permitem. O perfil `forge:kernel` é replicado antes do boot. A ordem principal é CFX → oxmysql → PR Bridge → Forge Core → ox_inventory. Renewed-Banking e pr_carkeys são obrigatórios para concluir a ativação. Quando o Housing é selecionado, o Hub instala o serviço de portas como dependência e o inicia antes do Housing e do Realtor. Os aliases do PR Bridge e as tabelas SQL continuam preservados.

Guia vigente: docs/recipe-installer.md. Não use executáveis antigos identificados como Forgebox; a distribuição atual é Forge Project 1.1.3.

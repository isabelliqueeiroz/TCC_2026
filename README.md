# SiteMatch — Trabalho de Conclusão de Curso (TCC)

Plataforma web que conecta empreendedores e desenvolvedores de software, permitindo publicar projetos, organizar requisitos por meio de um briefing guiado, negociar propostas, acompanhar contratações, solicitar ajustes e avaliar entregas.

**SENAI — Desenvolvimento de Sistemas | 2026**

**Integrantes:** Artur Coutinho Teixeira, Gabriel Vaz de Jesus, Henrique Assis de Souza, Isabelli Aparecida de Queiroz Pinto e Kauan Modesto Veloso.

**Professores:** Denani e Denis.

Este guia corresponde à versão `SiteMatch_TCC_Revisao_Final.zip` e ao banco de demonstração `SiteMatch_Banco_Completo_Professor.sql`. As instruções priorizam Windows e a execução local para avaliação acadêmica.

## 1. Instalação rápida (computador já configurado)

1. Extraia o ZIP e localize a pasta `TCC`, que contém `app`, `database`, `docs` e `public`.
2. Inicie o MySQL Server e importe **somente** `SiteMatch_Banco_Completo_Professor.sql` no MySQL Workbench, em uma instalação nova ou com o schema `projeto_match` vazio.
3. Copie `app/config/database.local.example.php` para `app/config/database.local.php` e informe o usuário e a senha do MySQL local.
4. Abra o terminal na raiz `TCC` e execute:

   ```cmd
   php -S localhost:8000 -t public
   ```

5. Acesse <http://localhost:8000/>. Para conferir a conexão, acesse <http://localhost:8000/teste-banco.php>.
6. Entre com uma das contas de demonstração da seção 7.

Se o computador ainda não possuir PHP ou MySQL, siga as instruções completas abaixo.

## 2. Requisitos e dependências

| Componente | Requisito / versão recomendada | Finalidade |
| --- | --- | --- |
| Sistema operacional | Windows 10/11, preferencialmente 64 bits | Ambiente descrito neste guia |
| PHP | PHP 8.4.x recomendado (projeto desenvolvido com PHP 8; ambiente original 8.4.1) | Processamento do back-end e servidor local |
| Extensões PHP | PDO, `pdo_mysql`, `mbstring`; sessões habilitadas | Conexão MySQL, tratamento de texto e autenticação |
| MySQL Server | MySQL Community Server 8.0.x, a partir de 8.0.16 para as restrições CHECK; dump original 8.0.40 | Banco de dados relacional |
| MySQL Workbench | Versão compatível com MySQL 8.0 (recomendado, não obrigatório) | Importação, inspeção e exportação do banco |
| Navegador | Chrome, Edge ou Firefox atualizado | Interface web |
| Editor | Visual Studio Code (opcional) | Inspeção e manutenção dos arquivos |

O PHP deve conseguir escrever no diretório de sessões definido pela instalação. Use versões atualizadas e suportadas dentro das linhas compatíveis; versões diferentes das utilizadas no projeto devem ser verificadas localmente.

**Não são necessários:** Apache, XAMPP, WampServer, Composer, Laravel, Node.js, npm, Python, Docker ou bibliotecas JavaScript instaladas separadamente. O projeto usa PHP nativo, HTML, CSS e JavaScript, sem etapa de compilação ou instalação de pacotes. O servidor embutido do PHP é suficiente para a apresentação local. Não utilize esse servidor em produção.

O Workbench é um cliente gráfico, não é o servidor MySQL. É preciso instalar e iniciar o MySQL Server mesmo que o Workbench já esteja instalado.

## 3. Instalar o PHP no Windows

Caso `php -v` já funcione no terminal, não reinstale o PHP: confira a versão e as extensões conforme a seção 3.3.

### 3.1. Download e configuração do PATH

- Download oficial: <https://windows.php.net/download/>
- Manual oficial: <https://www.php.net/manual/pt_BR/install.windows.manual.php>

1. Baixe o pacote ZIP do PHP 8.4 para Windows, x64, Non Thread Safe (NTS), adequado para execução pela linha de comando.
2. Extraia os arquivos, por exemplo, em `C:\php` (deve existir `C:\php\php.exe`).
3. Instale o Microsoft Visual C++ Redistributable v14 x64 compatível, se necessário. Consulte <https://learn.microsoft.com/pt-br/cpp/windows/latest-supported-vc-redist>.
4. No Windows, pesquise por **Editar as variáveis de ambiente do sistema** e abra **Variáveis de Ambiente**. Em `Path` do usuário (ou do sistema, se tiver permissão), selecione **Editar → Novo** e adicione `C:\php`.
5. Feche e reabra o terminal e, se estiver usando, o VS Code.
6. Execute:

   ```cmd
   where php
   php -v
   ```

   O terminal deverá informar o caminho do executável e uma versão PHP 8.x. Se houver múltiplas instalações, confirme que a primeira é a pretendida.

### 3.2. Habilitar as extensões

1. Execute `php --ini` para localizar o arquivo de configuração carregado.
2. Se ainda não existir `php.ini` na instalação, faça uma cópia de `php.ini-development` e nomeie a cópia como `php.ini` (não substitua uma configuração existente sem backup).
3. No arquivo `php.ini` efetivamente carregado, localize e habilite as linhas abaixo, removendo o ponto e vírgula inicial quando necessário. Para a instalação de exemplo:

   ```ini
   extension_dir = "C:\php\ext"
   extension=pdo_mysql
   extension=mbstring
   ```

   Se o PHP estiver em outra pasta, ajuste `extension_dir` para a pasta `ext` correspondente. Não duplique diretivas já habilitadas. O PDO normalmente já vem habilitado nas distribuições oficiais do PHP para Windows.
4. Salve o arquivo. Se o servidor PHP estiver aberto, encerre-o com `Ctrl+C` e inicie novamente.

### 3.3. Confirmar as extensões e sessões

No terminal:

```cmd
php --ini
php -m
php -r "echo implode(', ', PDO::getAvailableDrivers()), PHP_EOL;"
```

Na lista de módulos, devem aparecer `PDO`, `pdo_mysql`, `mbstring` e `session`. Na lista de drivers PDO, deve aparecer `mysql`. Se não aparecerem, confira o `php.ini` carregado, o caminho de `extension_dir` e as mensagens do PHP.

## 4. Instalar e configurar o MySQL

- MySQL Installer para a linha 8.0 no Windows: <https://dev.mysql.com/downloads/installer/>
- MySQL Workbench: <https://dev.mysql.com/downloads/workbench/>
- Manual de instalação: <https://dev.mysql.com/doc/refman/8.0/en/windows-installation.html>

1. Instale o **MySQL Server 8.0** e o **MySQL Workbench**. No instalador, selecione esses componentes; não é necessário instalar todos os produtos adicionais.
2. Configure o servidor para execução local, com TCP/IP habilitado e porta `3306` (porta padrão esperada pelo SiteMatch).
3. Defina uma senha para a conta administrativa do MySQL (normalmente `root`) e guarde-a. Essa senha é independente da senha de login do SiteMatch.
4. Configure o serviço do Windows para iniciar o servidor. Se necessário, abra `services.msc` e inicie o serviço MySQL (geralmente chamado `MySQL80`; o nome pode variar).
5. Abra o Workbench e conecte-se à instância local, com host `localhost`, porta `3306`, usuário e senha definidos na instalação.
6. Em uma aba SQL da conexão, execute:

   ```sql
   SELECT VERSION();
   ```

Se a consulta retornar a versão do servidor, a conexão do Workbench está funcionando.

## 5. Importar o banco completo do SiteMatch

### 5.1. Arquivo oficial para a entrega

Utilize **`SiteMatch_Banco_Completo_Professor.sql`**. Este arquivo contém tanto a estrutura das 13 tabelas quanto os dados de demonstração, já organizados e relacionados.

**Atenção:** ele foi preparado para um banco novo ou vazio. Não execute sobre uma instalação que já possua tabelas do SiteMatch. Faça backup de qualquer banco existente antes de decidir substituí-lo. Não apague tabelas ou bancos de outras aplicações.

### 5.2. Importação pelo Workbench

1. Certifique-se de que o PHP do SiteMatch esteja parado, se estiver em execução.
2. Abra a conexão local no MySQL Workbench (não use uma aba marcada `unconnected`).
3. Clique em **File → Open SQL Script** (`Ctrl+O`) e selecione `SiteMatch_Banco_Completo_Professor.sql`.
4. Deixe o arquivo inteiro aberto, sem texto selecionado. Execute tudo pelo primeiro botão de raio (Execute All or Selection).
5. Confira o painel **Action Output**. Não deve haver mensagens de erro (ícones vermelhos). Caso ocorra uma falha, interrompa a importação; não execute novamente trechos isolados sem verificar o estado do banco. Comandos de criação de tabelas no MySQL não são revertidos por uma transação de dados comum.
6. Atualize **SCHEMAS** pelo botão de recarregar. O banco `projeto_match` deve aparecer. Expanda a pasta **Tables**.

Também é possível copiar todo o conteúdo do arquivo SQL para uma aba conectada e executar. O arquivo já inclui `CREATE DATABASE IF NOT EXISTS` e `USE projeto_match`.

**Não execute adicionalmente** `database/schema.sql`, `database/seeds.sql`, `database/demo_artur_isabelli.sql`, `database/migrations/20261106_alinhar_contratacoes.sql` ou `SiteMatch_Organizacao_Final_Demo.sql`. São arquivos históricos ou de preparação de outras bases. Para esta entrega, o SQL completo os substitui.

### 5.3. Conferência da importação

O script já retorna contagens no final. Na base recém-importada, os números esperados são:

| Tabela | Registros |
| --- | ---: |
| `usuarios` | 17 |
| `clientes` | 9 |
| `desenvolvedores` | 8 |
| `habilidades` | 12 |
| `desenvolvedor_habilidades` | 37 |
| `projetos` | 17 |
| `briefings` | 17 |
| `briefing_versoes` | 18 |
| `propostas` | 14 |
| `mensagens` | 49 |
| `contratacoes` | 8 |
| `avaliacoes` | 3 |
| `portfolios` | 11 |

Para verificar as tabelas e os projetos por status:

```sql
USE projeto_match;
SHOW TABLES;
SELECT status, COUNT(*) AS quantidade
FROM projetos
GROUP BY status;
```

A base inclui dados fictícios e retrospectivos para demonstração acadêmica. Não representa transações comerciais reais. As contagens mudam quando novos registros são criados pelo sistema. O arquivo entregue foi reconstruído a partir do dump de 27/11/2026 e do script de organização; não é uma exportação feita após eventuais testes posteriores no computador da equipe.

### 5.4. Backup para restaurar após a demonstração

No Workbench, use **Server → Data Export**, selecione `projeto_match` e todas as tabelas, marque **Dump Structure and Data** e **Export to Self-Contained File**. Salve o arquivo em local seguro e clique em **Start Export**. Esse backup pode conter dados pessoais e hashes de senhas; não o publique. Em uma restauração, confira o schema e o conteúdo do dump antes de executar.

## 6. Configurar e iniciar o SiteMatch

### 6.1. Extrair os arquivos

Extraia `SiteMatch_TCC_Revisao_Final.zip` em uma pasta de sua preferência, como `C:\SiteMatch`. A pasta que contém diretamente `app`, `database`, `docs` e `public` é a raiz do projeto (`TCC`). Não é obrigatório colocá-la em `htdocs` se estiver utilizando o servidor embutido do PHP.

### 6.2. Configuração local do banco

Dentro de `app/config/`, faça uma cópia de `database.local.example.php` e renomeie para **`database.local.php`**. Não renomeie nem apague o modelo original. No novo arquivo, informe as credenciais da máquina:

```php
<?php

$usuarioBanco = 'root';
$senhaBanco = 'SUA_SENHA_DO_MYSQL';
```

Substitua os exemplos pelo usuário e pela senha reais do MySQL local. Utilize um usuário autorizado a consultar e modificar as tabelas de `projeto_match`; `root` é apenas o exemplo para a instalação acadêmica local. Se a senha contiver aspas simples ou barras invertidas, escape esses caracteres corretamente na string PHP. Não use a senha demonstrativa do SiteMatch como senha do MySQL, a menos que seja de fato a senha definida na instalação.

O arquivo `app/config/database.php` utiliza estas configurações:

| Configuração | Valor padrão |
| --- | --- |
| Host | `localhost` |
| Porta | `3306` |
| Banco | `projeto_match` |
| Codificação | `utf8mb4` |

Se o servidor usar outro host ou porta, ajuste `$hostBanco` e `$portaBanco` em `app/config/database.php`. O usuário e a senha devem permanecer no arquivo local. O `.gitignore` já exclui `database.local.php` do versionamento. Não compartilhe esse arquivo ou credenciais particulares no GitHub.

### 6.3. Executar o servidor PHP

Abra o terminal (Prompt de Comando ou terminal do VS Code) na **raiz do projeto**, por exemplo:

```cmd
cd /d "C:\SiteMatch\TCC"
php -S localhost:8000 -t public
```

Ajuste o caminho conforme a pasta extraída. O comando `cd /d` é próprio do Prompt de Comando do Windows. Se estiver no PowerShell, utilize `cd "C:\SiteMatch\TCC"`.

Se o terminal já estiver dentro da pasta `public`, execute apenas:

```cmd
php -S localhost:8000
```

Não combine `cd public` com `-t public`, pois isso faria o PHP procurar uma segunda pasta `public` dentro da primeira.

Mantenha o terminal aberto enquanto utiliza a aplicação. Para parar o servidor, pressione `Ctrl+C`. Se a porta 8000 estiver ocupada, encerre o servidor anterior ou utilize outra porta, por exemplo `php -S localhost:8001 -t public` (na raiz), e acesse a URL correspondente.

### 6.4. Endereços locais

| Página | Endereço |
| --- | --- |
| Página inicial | <http://localhost:8000/> |
| Login | <http://localhost:8000/login.php> |
| Cadastro | <http://localhost:8000/cadastro.php> |
| Teste do banco | <http://localhost:8000/teste-banco.php> |
| Painel (redirecionamento por perfil) | <http://localhost:8000/painel.php> |

Na página de teste do banco, a mensagem esperada é `Conexão com o banco realizada com sucesso!`. A página inicial e o formulário de login podem abrir antes de uma conexão com o MySQL; por isso, confirme o diagnóstico e faça login para verificar a integração.

**Importante:** `public/` é a raiz web. Não abra arquivos PHP com duplo clique no Explorador, nem utilize a extensão Live Server como substituta do PHP. Não use `http://localhost:8000/public/login.php`. Os caminhos de CSS, JS e imagens partem da raiz web.

Se for utilizado Apache, configure o DocumentRoot do site ou VirtualHost para apontar diretamente para `TCC/public`, com PHP configurado. A pasta `app` não deve ser exposta como raiz pública. O modo com servidor PHP embutido é o recomendado para reproduzir a apresentação.

## 7. Contas de demonstração

| Perfil | E-mail | Senha |
| --- | --- | --- |
| Artur — Desenvolvedor | `artur.demo@sitematch.test` | `SiteMatch@2026!` |
| Isabelli — Cliente | `isabelli.demo@sitematch.test` | `SiteMatch@2026!` |

As credenciais acima são exclusivas da base acadêmica distribuída. Os demais registros de usuário foram mantidos para compor os projetos e as conversas, mas os hashes particulares foram removidos e os e-mails pessoais substituídos no SQL de entrega. Para testar um terceiro login, cadastre uma nova conta na aplicação.

Para utilizar ambos os perfis simultaneamente, abra uma janela normal e outra anônima (ou dois navegadores/perfis de navegador diferentes). Duas abas na mesma sessão podem compartilhar o login. Mantenha a mesma URL/porta em ambas as janelas.

## 8. Funcionalidades e roteiro de demonstração

| Recurso | Exemplo na base de demonstração |
| --- | --- |
| Dashboard e propostas do desenvolvedor | Artur, com 7 propostas iniciais e 3 contratações ativas/em revisão |
| Pesquisa e briefing | Sistema de controle de estoque, de Isabelli, inicialmente sem propostas |
| Negociação e chat | Loja de artigos esportivos; conversas com diferentes clientes |
| Proposta definitiva e aceite | Loja virtual de roupas, de Isabelli |
| Contratação em andamento e ajustes | Site institucional para escola, de Ricardo Almeida |
| Confirmação de entrega | Aplicativo de agendamento para clínica odontológica |
| Histórico e reputação | Site para cafeteria artesanal, concluído |
| Busca de profissionais e portfólio | Pesquisa pelo nome Artur ou pelas tecnologias cadastradas |

Fluxo principal: publicação do projeto em quatro etapas → consulta do briefing → proposta preliminar → negociação pelo chat → proposta definitiva → aceite do cliente → contratação → entrega → solicitação opcional de ajustes e nova entrega → conclusão → avaliação → histórico.

A conta de cliente pode publicar e gerenciar projetos, pesquisar profissionais, comparar propostas e acompanhar contratações. A conta de desenvolvedor pode editar perfil, habilidades e portfólio, pesquisar projetos, negociar e acompanhar as entregas. O envio de mensagens é vinculado à proposta; não se trata de chat por WebSocket em tempo real.

Antes de ensaiar ações que alterem o banco, exporte um backup. Se a finalidade for apenas inspeção, não aceite propostas nem conclua contratações sem necessidade. Preserve o projeto de estoque sem propostas para demonstrar um fluxo novo.

## 9. Estrutura do projeto

```text
TCC/
├── app/
│   ├── config/         # Conexão PDO, credenciais locais e proteção CSRF
│   ├── controllers/    # AuthController.php (autenticação)
│   ├── models/         # Consultas SQL e regras de negócio
│   └── views/          # Páginas PHP e componentes compartilhados
├── database/
│   ├── migrations/     # Migração histórica
│   ├── schema.sql      # Estrutura original
│   ├── seeds.sql       # Dados iniciais
│   └── demo_artur_isabelli.sql  # Script demonstrativo anterior
├── docs/               # Guias, protótipos, testes e revisão final
├── public/             # Única raiz pública do servidor
│   ├── cliente/        # Rotas do cliente
│   ├── desenvolvedor/  # Rotas do desenvolvedor
│   ├── css/            # Estilização das interfaces
│   ├── js/             # Interações em JavaScript
│   ├── img/            # Logo, favicon e recursos visuais
│   └── index.php       # Página de entrada, além das outras rotas PHP
├── .gitignore          # Exclusão de arquivos locais do Git
└── README.md           # Instruções de instalação e uso
```

A organização separa entrada das requisições, processamento, persistência e apresentação, seguindo uma estrutura modular inspirada em MVC. As rotas PHP em `public/` validam a sessão e os dados, acionam controllers/models quando necessário e carregam as views de `app/views/`.

### Arquivos importantes para a análise técnica

| Arquivo ou diretório | Responsabilidade |
| --- | --- |
| `app/config/database.php` | Conexão MySQL via PDO |
| `app/config/csrf.php` | Geração e validação do token de formulário |
| `app/controllers/AuthController.php` | Cadastro e autenticação |
| `app/models/Usuario.php` | Persistência de usuários |
| `app/models/Projeto.php` | Publicação de projetos e briefing |
| `app/models/Proposta.php` | Propostas do desenvolvedor |
| `app/models/PropostaCliente.php` | Consulta e decisão sobre propostas |
| `app/models/Mensagem.php` e `Conversa.php` | Mensagens e conversas |
| `app/models/Contratacao.php` | Contratação |
| `app/models/ExecucaoProjeto.php` | Entrega, ajustes e conclusão |
| `app/models/Avaliacao.php` e `Historico.php` | Avaliações e histórico |
| `app/models/Perfil.php` e `Portfolio.php` | Perfil e portfólio profissional |
| `public/css/` e `public/js/` | Identidade visual, comportamento e interatividade |
| `docs/testes/roteiro-teste-funcional.md` | Roteiro de testes funcionais |
| `docs/REVISAO_FINAL.md` | Registro da revisão técnica |

O arquivo vazio `bando.db` e o arquivo avulso `sql.sql` presentes no ZIP são sobras de desenvolvimento; não são necessários à instalação. O banco utilizado pelo sistema é exclusivamente MySQL, por meio do PDO MySQL.

## 10. Banco de dados e segurança

O banco relacional utiliza InnoDB e `utf8mb4`. `usuarios` concentra a autenticação; `clientes` e `desenvolvedores` representam os perfis. `habilidades` e `desenvolvedor_habilidades` formam um relacionamento N:N. Projetos possuem briefings e versões; propostas relacionam projetos, desenvolvedores e, quando vinculadas, versões de briefing. Mensagens pertencem às propostas. Contratações preservam a proposta aceita e a versão acordada; avaliações são vinculadas à contratação; portfólios pertencem aos desenvolvedores.

O sistema implementa hash de senhas com `password_hash()` e validação com `password_verify()`, controle de sessão e perfil, verificações de propriedade, consultas parametrizadas via PDO, transações nas operações críticas e tokens CSRF nos formulários POST. São medidas de proteção básica, não certificação ou auditoria completa de segurança.

## 11. Solução dos problemas mais comuns

| Sintoma | Causa provável / solução |
| --- | --- |
| `'php' não é reconhecido` | PHP ausente do PATH. Confira a instalação, execute `where php` e reabra o terminal. |
| `Directory public does not exist.` | O terminal já está dentro de `public` ou em pasta incorreta. Use `php -S localhost:8000` dentro de `public`; use `-t public` apenas na raiz. |
| `Failed to listen` / porta em uso | Encerre o servidor anterior ou utilize outra porta. |
| `404 Not Found` / login.php não encontrado | Confirme que o servidor tem `public` como raiz e acesse `/login.php`, sem `/public/` no endereço. |
| Página sem estilos ou imagens | Confira a raiz web e a extração completa do ZIP. Atualize a página com `Ctrl+F5`. |
| `Arquivo de configuração local do banco não encontrado.` | Crie `app/config/database.local.php` a partir do modelo. Confira se o Windows não adicionou `.txt` ao final. |
| `Erro ao conectar com o banco de dados.` | Leia o erro técnico no terminal PHP. Verifique serviço MySQL, porta, banco importado, usuário, senha e driver PDO. |
| `could not find driver` | Habilite `pdo_mysql` no `php.ini` carregado e reinicie o servidor. |
| `Call to undefined function mb_strlen()` (ou outra função mb_*) | Habilite `mbstring` no `php.ini` e reinicie o PHP. |
| `Access denied for user` (1045) | Usuário, senha ou permissões do MySQL incorretos. Verifique o arquivo local. |
| `Unknown database 'projeto_match'` (1049) | Importe o SQL completo em uma instalação nova ou confira o nome do banco. |
| `No database selected` (1046) | Se estiver executando consultas avulsas, utilize `USE projeto_match;`. O SQL completo já contém esse comando. |
| `Table already exists` (1050) ou `Duplicate entry` (1062) | Pode haver uma importação anterior ou parcial. Pare e confira o schema; não reexecute o script sobre tabelas existentes. |
| Workbench mostra `Not connected` ou raio cinza | Abra uma conexão com o servidor MySQL antes de abrir e executar o script. |
| `Formulário expirado ou inválido` (403) | Atualize a página, confira a sessão e faça login novamente. Não desative o CSRF. |
| Login demonstrativo não funciona | Verifique se importou o SQL correto e se está usando os e-mails `.test` e a senha da seção 7; não use os e-mails antigos. |
| Sublinhados do Intelephense no VS Code | O analisador pode não identificar variáveis recebidas pelas views. Confira a mensagem real e use `php -l caminho/do/arquivo.php` para verificar sintaxe; isso não substitui teste de execução. |

Para um diagnóstico inicial, confirme o resultado de `php -v`, `php --ini`, `php -m`, `SELECT VERSION();` no Workbench e a página `/teste-banco.php`. Não compartilhe senhas ou arquivos privados ao relatar erros.

## 12. Limitações, testes e melhorias futuras

A versão entregue destina-se a execução local e demonstração acadêmica. Não requer serviços de e-mail, APIs externas, gateway de pagamento, instalação de dependências de front-end ou serviços de tempo real. Recuperação de senha por e-mail, pagamentos integrados, notificações em tempo real, relatórios avançados e PWA não estão implementados como funcionalidades finais. O protótipo do Figma inclui conceitos que não necessariamente foram implementados.

A revisão técnica registrou testes de sintaxe, renderização e navegação, além de testes funcionais em ambiente adaptado. A equipe deve confirmar a importação e a execução no MySQL real da máquina de avaliação. A instalação descrita neste README foi conferida contra os arquivos entregues, mas não executada integralmente em um novo computador Windows nesta revisão. Não se trata de uma homologação de produção, de segurança ou de desempenho.

## 13. Arquivos da entrega e referências

- `SiteMatch_TCC_Revisao_Final.zip` — código-fonte revisado.
- `SiteMatch_Banco_Completo_Professor.sql` — estrutura e dados demonstrativos para instalação nova.
- `README.md` — este guia; deve ser colocado na raiz do projeto, substituindo o README anterior.
- Documentação acadêmica e apresentação final — materiais complementares da equipe.
- Quadro Kanban: <https://trello.com/b/ZAoAyLyk/sitematch-desenvolvimento-do-tcc> (acesso sujeito às permissões do Trello).

**Documentação técnica oficial:**

- PHP no Windows: <https://www.php.net/manual/pt_BR/install.windows.php>
- Servidor embutido PHP: <https://www.php.net/manual/pt_BR/features.commandline.webserver.php>
- PDO MySQL: <https://www.php.net/manual/pt_BR/ref.pdo-mysql.php>
- MySQL 8.0: <https://dev.mysql.com/doc/refman/8.0/en/>

---

SiteMatch — Conectando ideias, profissionais e oportunidades.

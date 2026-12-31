# ✨ Clear

**Painel de Clear Multi Funções para seu Discord.**

Painel independente para Windows que reúne organização de conversas, limpeza de mensagens, acompanhamento de chamadas e operações, exportações e personalização.

Este repositório disponibiliza as versões do aplicativo para download. Os fontes completos do projeto não são publicados aqui.

## ✨ Novo: Clear 0.20

- **Visual novo**, mais limpo, com o mesmo desenho em todas as telas.
- **Prévia de cada função** antes de usar: o que ela faz, se dá para desfazer e se pede token.
- **Para no primeiro erro 401**: se o Discord encerrar a sessão, o Clear avisa uma vez em vez de insistir.
- **Transições estáveis**, sem piscar nem recomeçar animações quando os dados mudam.
- **Doze temas** com cor própria e **busca rápida** com Ctrl+K.

Tudo o que mudou está nas [notas da 0.20.0](https://github.com/Kevinzada/Clear/releases/tag/v0.20.0).

## ⚡ Desde a 0.19: reescrito em Rust

A versão **0.19** troca o Electron por uma casca nativa em **Rust (Tauri 2)**. As funções são as mesmas, e o painel ficou muito mais rápido para abrir, principalmente em PCs mais fracos.

| | 0.18.4 (Electron) | **0.19 (Rust)** |
|---|---:|---:|
| Painel com os dados na tela | ~4,5 s | **0,39–0,44 s** |
| Janela do motor piscando ao abrir | 0,5–1 s visível | **nunca aparece** |
| Download | 172 MB | **80 MB, um só `.exe`** |
| Espaço em disco depois de abrir | 599 MB | **323 MB** |
| Analisar pacote de dados (~1 milhão de registros) | 23,2 s | **1,95 s** (11,9×) |
| Casca do app (memória) | 361 MB | **30 MB** |

Detalhes, testes e tudo o que mudou estão nas [notas da 0.19.0](https://github.com/Kevinzada/Clear/releases/tag/v0.19.0).

> [!WARNING]
> **Token e contas pessoais:** o Discord não permite automatizar contas pessoais. Ao usar funções com o token da conta, ele pode encerrar a sessão em segundos e, em caso de repetição, limitar ou suspender a conta. O Clear avisa, para no primeiro erro 401 e trava o Clear All, mas **não impede** que isso aconteça.

## 📸 Conheça a interface

Capturas do painel com dados de exemplo. Clique nas imagens para ampliar.

### 🏠 1. Início:

[![Tela inicial do Clear](imagens/01-inicio.png)](imagens/01-inicio.png)

### 🧰 2. Funções:

[![Funções do Clear](imagens/02-funcoes.png)](imagens/02-funcoes.png)

### 🧹 3. Limpeza:

[![Área de limpeza](imagens/03-limpeza.png)](imagens/03-limpeza.png)

### 🗂️ 4. Seu espaço:

[![Organização de servidores e conversas](imagens/04-seu-espaco.png)](imagens/04-seu-espaco.png)

### 📂 5. Dados e análise de pacote:

[![Análise do pacote de dados](imagens/05-dados.png)](imagens/05-dados.png)

### 🎨 6. Temas e aparência:

[![Temas e personalização](imagens/06-temas.png)](imagens/06-temas.png)

### 💎 7. Nitro e insígnias:

[![Nitro e insígnias](imagens/07-nitro-insignias.png)](imagens/07-nitro-insignias.png)

## 📥 Baixar:

1. 📦 Abra a seção **Releases** deste repositório.
2. Escolha a versão desejada. Versões identificadas como **Pre-release** estão em fase de testes.
3. 📥 Em **Assets**, baixe **Clear-0.20.0-Windows-x64.exe** (versão atual). Nas versões seguintes, escolha o executável com o número correspondente.
4. ▶️ Abra o arquivo baixado.

Os arquivos automáticos chamados **Source code (zip)** e **Source code (tar.gz)** contêm os arquivos deste repositório, não o aplicativo. Para usar o Clear, baixe o executável anexado à Release.

## 💻 Requisitos:

- Windows 10 ou 11 de 64 bits.
- Microsoft Edge WebView2 Runtime (a partir da 0.19). Já vem no Windows 11 e na maioria dos Windows 10 atualizados.
- Conexão com a internet para os recursos que acessam o Discord.
- Navegador para concluir a autorização quando esse modo de conexão for escolhido.
- Permissão de escrita nas pastas temporárias e de dados do usuário.
- Discord desktop para os recursos de integração com o cliente local, como Rich Presence.

**O Clear é portátil.** É um único executável: não precisa instalar Python, Node.js ou Qt separadamente. Esses componentes vão dentro do `.exe` e são preparados uma vez em `%LOCALAPPDATA%\Clear\runtime`. Não há um assistente de instalação.

## 🚀 Primeiro uso:

1. Abra o executável e siga a conexão oferecida pelo painel.
2. Se escolher autorizar pelo navegador, confira a conta e conclua a autorização no Discord.
3. ✅ Quando aparecer **Retorno recebido**, volte ao Clear. A confirmação da conexão acontece no próprio painel.
4. Confira os recursos disponíveis para sua forma de conexão antes de iniciar uma operação.

A conexão pelo navegador com os escopos `identify` e `guilds` permite consultar perfil e servidores. Ela, sozinha, não autoriza limpeza de DMs nem alterações na conta. Os recursos dependem do modo de conexão e dos acessos disponíveis.

## 🧰 O que o painel reúne:

- 💬 **Organização** de conversas e servidores.
- 🧹 **Limpeza de mensagens** com acompanhamento da operação, quando a conexão permite.
- 🎧 **Monitoramento de chamadas** e estados disponíveis.
- 📂 **Exportações e análise local** do pacote de dados do Discord.
- 📊 **Histórico, progresso e estimativas** das operações.
- 🎨 **Temas e personalização** da interface.

## 🔄 Atualizar:

No aplicativo, acesse **Ajustes → Sobre → Atualizações do Clear** e clique em **Ver atualizações no GitHub**. A página de Releases abrirá no seu navegador.

1. Feche a versão aberta do Clear.
2. Baixe o executável da nova Release.
3. Abra a nova versão e conecte novamente sua conta se for solicitado.

As atualizações são manuais nesta distribuição. Publicar uma Release nova não atualiza automaticamente uma cópia já baixada.

## 🔎 Conferir o download:

Quando a Release incluir **verificar-download.txt**, você pode conferir o arquivo pelo PowerShell, na pasta em que fez o download:

```powershell
# PowerShell · verificar-download · Clear para Windows · Windows · PowerShell
Get-FileHash -LiteralPath '.\Clear-0.20.0-Windows-x64.exe' -Algorithm SHA256
```

Compare o resultado com o hash publicado para o mesmo arquivo. O SHA-256 verifica se os arquivos correspondem; não é uma assinatura digital do desenvolvedor.

## 🐛 Relatar um problema:

Na seção **Issues**, informe a versão do Clear, sua versão do Windows, o recurso utilizado e os passos para reproduzir. Se houver uma mensagem de erro, inclua o texto ou uma captura com os dados pessoais ocultados.

Não publique tokens, códigos de autorização, credenciais, bancos de dados do perfil ou arquivos pessoais nos relatos.

## ⚙️ Componentes:

A partir da 0.19, o Clear utiliza Rust (Tauri 2 e WebView2) na janela e no sistema, JavaScript/Node.js nas funções com o Discord e Python com Qt/PySide6 no motor das operações. A 0.18.4 e anteriores usam Electron. Os componentes de terceiros mantêm suas próprias licenças e avisos, incluídos na distribuição. O aplicativo também oferece a opção de consultar licenças na área **Sobre**.

Projeto independente, sem vínculo oficial com o Discord.

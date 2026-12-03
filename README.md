# SteamArt Forge

Aplicativo desktop leve para **Windows 10/11 (64-bit)** que audita automaticamente toda a sua biblioteca da Steam (jogos instalados em múltiplos discos, não instalados e atalhos não-Steam), identifica capas ausentes, corrompidas ou com *fallback* borrado e aplica as melhores artes oficiais/comunidade do **SteamGridDB** — com prévia visual (**Dry-Run**), **backup automático** e **rollback em 1 clique**.

---

## Download

Baixe a versão mais recente pronta para usar na página de **Releases**:

- [**Baixar SteamArt Forge (`steamart-forge.exe`)**](https://github.com/alexdzindzik/SteamArt-Forge/releases/latest)

> *(Nota: este repositório público distribui exclusivamente o executável compilado e sua documentação de uso.)*

---

## Principais Recursos

- **Descoberta Multi-Unidade (`C:`, `D:`, `E:`, ...)**:
  - Localiza a Steam pelo Registro do Windows e lê automaticamente todas as bibliotecas configuradas (`libraryfolders.vdf`), além de permitir adicionar pastas manualmente.
  - Suporte a múltiplas contas Steam (`userdata/<SteamID3>`) e jogos **não-Steam** (`shortcuts.vdf`).
  - Audita jogos **instalados e não instalados** da conta (funciona com perfis públicos ou privados, sem precisar de login/senha da Steam).
- **Detecção Inteligente de Capas Faltando**:
  - Identifica capas verticais ausentes, corrompidas, vazias (`0` bytes) e **fallbacks borrados** gerados automaticamente pela Steam para jogos antigos.
  - Suporta as 5 categorias de arte: **Grid Vertical (`600x900`)**, **Grid Horizontal**, **Hero**, **Logo** e **Icon**.
- **Integração com SteamGridDB API v2**:
  - Busca por Steam AppID (e por nome como fallback para não-Steam), ranqueia por qualidade, resolução e votos da comunidade, e permite escolher entre os top 5 candidatos.
  - Foco padrão em **buscar apenas capas que estão faltando**, respeitando *rate limits* com retry/backoff automático.
- **Segurança: Dry-Run, Backup & Rollback**:
  - Mostra comparação visual **Antes × Depois** antes de gravar qualquer arquivo.
  - Cria snapshot automático de backup em `%LOCALAPPDATA%\SteamArtForge\backups\` antes de sobrescrever arquivos e permite desfazer uma sessão inteira ou um jogo individual com 1 clique.
  - Exportação de relatório final em **JSON** e **CSV**.

---

## Requisitos

1. **Windows 10 ou Windows 11 (64-bit)** (WebView2 nativo já incluído no Windows 11 e atualizado via Edge no Windows 10).
2. Uma **API Key gratuita do SteamGridDB**: gere a sua em [steamgriddb.com/profile/preferences/api](https://www.steamgriddb.com/profile/preferences/api).

---

## Como Usar

1. Baixe `steamart-forge.exe` em [**Releases**](https://github.com/alexdzindzik/SteamArt-Forge/releases/latest) e execute.
2. Abra a aba **Configurações**, cole sua **API Key do SteamGridDB** e clique em **Salvar** (opcionalmente clique em **Testar Conexão**).
3. Na aba **Biblioteca**, confira sua conta Steam no topo e aguarde/clique em **Escanear Biblioteca**.
4. Use o filtro padrão **Capas Verticais Faltando** (ou filtre por unidade/disco) e clique em **Buscar Capas Faltando (Dry-Run)**.
5. Na aba **Prévia (Dry-Run)**, revise as capas sugeridas (*Antes × Depois*), troque candidatos se quiser e clique em **Aplicar Alterações (c/ Backup)**.
6. Feche e reabra o cliente da Steam caso ele estivesse aberto durante a aplicação para visualizar todas as novas capas imediatamente.

---

## Privacidade & Segurança Local

- **Nenhuma telemetria** é enviada a terceiros além das consultas diretas feitas por você à API oficial do SteamGridDB.
- Sua **API Key** é armazenada criptografada localmente no **Cofre de Credenciais do Windows** (*Windows Credential Manager*).
- Cache, histórico e backups ficam salvos apenas localmente em `%LOCALAPPDATA%\SteamArtForge\`.

### Verificação de Integridade (`SHA256SUMS.txt`)

Você pode conferir a autenticidade do executável baixado no PowerShell comparando com o arquivo `SHA256SUMS.txt` anexo na Release:

```powershell
Get-FileHash .\steamart-forge.exe -Algorithm SHA256
```

### Aviso do Windows Defender SmartScreen

Por ser um executável independente distribuído sem certificado comercial pago de assinatura de código (Authenticode/EV), o Windows SmartScreen pode exibir *"O Windows protegeu o computador"* na primeira execução. Para executar após verificar o hash `SHA256SUMS.txt`, clique em **Mais informações** → **Executar assim mesmo**.

---

## Licença

Consulte o arquivo [LICENSE](LICENSE) para os termos de uso e distribuição.

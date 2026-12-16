# Nodekeeper — instruções para o Claude

Monitor de hardware para Windows (vários PCs numa só tela). Nome do produto: **Nodekeeper**; por dentro o código
continua `HwMon`. Gratuito e open source (MIT), repositório público `acboer/Nodekeeper`, site https://nodekeeper.app.
Converse com o usuário em português.

## Estrutura
- `src/HwMon.Collector`: serviço do Windows (`Nodekeeper.Service.exe`), coleta os sensores e serve a API HTTPS (porta 47821).
- `src/HwMon.App`: painel e widget (WPF, `Nodekeeper.exe`). `HwMon.Client`, `HwMon.Core`, `HwMon.Inventory`, `HwMon.Cli`: bibliotecas e linha de comando.
- `tests/HwMon.Tests`: testes automáticos.
- `instalador/`: Inno Setup; `gerar.ps1` publica e gera `publish/NodekeeperSetup-<versão>.exe`.
- `site/`: site estático, publicado no GitHub Pages pelo workflow `Site` a cada push no `main` que mexa em `site/`.
- `design/nodekeeper/`: identidade visual (cores, fontes Manrope, ícones). `docs/screenshots/`: imagens do README.
- `Documentação/Plano - Novas funções.md`: plano de desenvolvimento e etapas. Atualize quando uma etapa mudar de situação.

## Compilar e testar
```
dotnet build HardwareMonitor.sln -c Release -nologo
dotnet test tests/HwMon.Tests/HwMon.Tests.csproj -c Release -nologo --no-build
```
A versão fica em `src/HwMon.App/HwMon.App.csproj` (`<Version>`).

## Regras do projeto
- **Commits:** autor `acboer <332473333+acboer@users.noreply.github.com>` (nunca o e-mail pessoal). Mensagem numa
  linha descritiva; terminar com a linha `Co-Authored-By` do Claude.
- **Releases:** o push de uma tag `v*` roda o workflow de release, que gera o instalador e o anexa a um rascunho.
  **Quem clica em Publicar é o usuário.** As releases são pre-release.
- Force push e mover tags só com OK explícito do usuário.
- **Nunca abrir o painel daqui**: o app do Claude virtualiza o `%AppData%` e o painel gravaria numa cópia (pareamentos
  e tokens se perdem). Peça ao usuário para abrir pelo menu Iniciar. Instaladores que pedem UAC: o usuário executa.
- **Não versionar:** leituras do HWMonitor/LHM (`HWMonitor_*.txt`, `LHM_*.txt`, têm números de série), imagens de
  referência de outros produtos, imagens de jogos (direitos autorais), vídeo bruto. Downloads só com permissão.
- **Textos da interface:** sempre traduzíveis. O texto em português no código é a chave; a tradução vai em
  `src/HwMon.Core/Idiomas/en.json`. O serviço fala português e cada painel traduz.
- **Privacidade primeiro:** nada sai da rede local sem o usuário ativar. Qualquer envio novo entra no `PRIVACY.md`.
- Visual: tema escuro com gradiente e vidro (violeta `#A08CFF`, magenta, índigo), fonte Manrope. Evitar ciano sobre
  grafite (lembra o produto Corewise, de outra empresa).

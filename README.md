<div align="center">

<img src="assets/icone.svg" alt="FrameForge" width="96" />

# FrameForge

**Ajuste o Windows para edição, transmissão e jogos, e desfaça qualquer mudança com um clique**

[Conhecer](https://paulocodex.com/frameforge) · [Baixar grátis](https://github.com/Paulothedeveloper/FrameForge-showcase/releases/latest) · [Ver todos os projetos](https://paulocodex.com/projetos) · [Contato](mailto:contato@paulocodex.com)

<img src="assets/hero-banner.svg" alt="FrameForge — Mede antes de mexer" width="880" />

<br/><br/>

<img src="assets/tela.png" alt="Tela inicial do FrameForge com perfil completo da máquina, leitura somente leitura e resumo de segurança" width="880" />

</div>

O FrameForge mede a sua máquina antes de propor qualquer ajuste, simula o plano completo sem tocar em um único byte do sistema e guarda o estado anterior no histórico local. Se não gostar de alguma mudança, basta desfazer um item ou a execução inteira com um clique. Funciona em qualquer PC com Windows 7, 10 ou 11 (Intel, AMD ou NVIDIA).

_Telas reais da versão atual (`v3.1.0`). Nenhum dado pessoal ou chave é exposto nesta vitrine._

| | |
|---|---|
| **O que é** | Otimizador universal e 100% reversível para Windows 7, 10 e 11 em aplicativo desktop nativo (`.exe`). |
| **O que faz** | Audita o hardware, aplica 27 módulos reversíveis com simulação e rollback, faz debloat seguro, benchmark de DNS, limpeza de shaders e traz Overlay de FPS. |
| **Para que serve** | Preparar o computador para edição de vídeo, transmissão ao vivo ou jogos sem scripts cegos e com volta garantida. |
| **Situação** | Grátis · Download disponível em Releases |

## Funções

- **Mede antes de mexer:** lê processador, placa de vídeo, memória, SSD/HDD, versão do Windows (7, 10 ou 11) e estabilidade de 30 dias em modo somente leitura, pulando automaticamente o que não é seguro para a sua máquina.
- **27 módulos reversíveis + Perfis JSON:** escolha pontos de partida (*Edição de vídeo*, *Transmissão*, *Jogos*, *Desenvolvimento*, *Privacidade*), simule antes de aplicar, crie **Ponto de Restauração do Windows** em 1 clique e exporte/importe seu perfil em JSON.
- **Diário com rollback em 1 clique:** toda mudança reversível registra o estado anterior protegido por lista fechada de segurança para desfazer na ordem certa.
- **Debloat v2 e Hub WinGet:** remova 24 aplicativos UWP seguros (com opção de *Provisioned Packages*) e instale ou atualize 16 ferramentas oficiais pelo WinGet.
- **Rede, DNS Benchmark, Inicialização, Shaders e Windows Update:** meça o ping real de Cloudflare, Google e Quad9 antes de trocar o DNS, limpe o cache DNS, gerencie a inicialização de forma reversível, limpe 5 caches de shaders (DirectX, NVIDIA, AMD, Steam) e ative o perfil **Só Segurança** do Windows Update.
- **Overlay Gamer de FPS seguro para anti-cheat:** mede FPS, 1% Low, frametime, CPU, RAM e Ping via ETW do Windows (zero injeção de DLL), com 4 cantos em 1 clique, Click-Through e gravação de benchmark em CSV.
- **Software padrão do Windows:** executável `.exe` com instalador nativo (`--install` / `--uninstall`), atalho no Menu Iniciar e Área de Trabalho, ícone na bandeja, Modo Admin em 1 clique e 6 idiomas.

## Telas reais do aplicativo

<div align="center">

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/modulos.png" alt="Tela de 27 Módulos Reversíveis com filtros por categoria, simulação e perfis JSON" width="100%"/><br/>
      <sub><b>27 Módulos Reversíveis</b> · Simulação, categorias e perfis JSON</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/desempenho.png" alt="Tela de Desempenho ao vivo e configuração do Overlay Gamer de FPS" width="100%"/><br/>
      <sub><b>Desempenho & Overlay FPS</b> · ETW DXGI sem DLL + 4 cantos em 1 clique</sub>
    </td>
  </tr>
</table>

<img src="assets/rede.png" alt="Tela de Rede, Benchmark de DNS, Inicialização Reversível, Limpador de Shaders e Perfis Windows Update" width="880" />
<br/>
<sub><b>Rede, Início, Shaders & Windows Update</b> · Benchmark de DNS, limpeza de shaders e perfil Só Segurança</sub>

</div>

## Instalação e Dependências

1. Instale as dependências oficiais:
   - **[.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)** (Microsoft)
   - **[Node.js 18+ LTS](https://nodejs.org/)** (motor local em `127.0.0.1`)
   - **Microsoft Edge WebView2 Runtime** (já vem instalado no Windows 11)
2. Baixe **`FrameForge-v3.1.0-win-x64.zip`** na aba **[Releases](https://github.com/Paulothedeveloper/FrameForge-showcase/releases/latest)**.
3. Extraia e execute **`FrameForge.exe --install`** para instalar como software padrão do Windows (com atalhos no Menu Iniciar, Área de Trabalho e registro em Aplicativos Instalados).

**Requisitos:** Windows 7, 10 ou 11 de 64 bits (qualquer desktop ou notebook).

## Dúvidas

**O FrameForge envia algum dado do meu computador?**  
Não. Tudo roda localmente em `127.0.0.1` com trava de origem e cabeçalho próprio. Nenhum dado sai da máquina.

**Se eu não gostar de uma mudança, consigo voltar atrás?**  
Sim. Todo módulo marcado com o selo **DESFAZ** grava o estado anterior no histórico local e pode ser revertido com um clique.

**É gratuito?**  
Sim, 100% gratuito.

## Contato

contato@paulocodex.com

Esta é a página de apresentação. Veja os outros projetos em [paulocodex.com/projetos](https://paulocodex.com/projetos).

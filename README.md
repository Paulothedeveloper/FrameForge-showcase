<p align="center"><img src="assets/banner.png" alt="FrameForge: ajuste o Windows para edição, transmissão e jogos, e desfaça com um clique." width="100%"></p>

<p align="center"><img src="assets/banner-motion.gif" alt="Animação: uma caixa de seleção desenha as alças em volta de MEXER e um cursor azul aponta para ela." width="100%"></p>

# FrameForge

**ajuste o Windows para edição, transmissão e jogos, e desfaça com um clique.** Otimizador do Windows 7, 10 e 11 que mede a máquina, simula o plano completo sem alterar nada e desfaz qualquer mudança com um clique. Tudo local.

Este repositório é uma **vitrine aberta**: capturas reais da interface e a descrição dos recursos. Não tem código-fonte do app.

- Baixar grátis (v3.1.0): <https://github.com/Paulothedeveloper/FrameForge-showcase/releases/latest>
- Site: <https://paulocodex.com/frameforge>
- Página: <https://paulothedeveloper.github.io/FrameForge-showcase/>

## Telas

Capturas reais do app, de uma versão anterior (2.10.0, como aparece no canto da tela). Algumas áreas aparecem sem medição porque a captura foi feita sem permissão de administrador.

**Perfil da máquina (só leitura)**

<img src="assets/capturas/01-perfil-da-maquina.jpg" width="640" alt="FrameForge mostrando o perfil da máquina em modo somente leitura com resumo e hardware">

**Módulos reversíveis e plano**

<img src="assets/capturas/02-modulos.jpg" width="640" alt="FrameForge com pontos de partida, plano de mudanças e módulos com selo Desfaz">

**Desempenho e Overlay de FPS**

<img src="assets/capturas/03-desempenho.jpg" width="640" alt="FrameForge com a tela de desempenho e as opções do Overlay Gamer de FPS">

**Rede (DNS), início e shaders**

<img src="assets/capturas/04-rede-inicio-shaders.jpg" width="640" alt="FrameForge com seletor de DNS, programas de inicialização e limpador de cache de shaders">

## Grátis

O FrameForge é **gratuito**.

1. Instale o [.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) e o [Node.js 18+](https://nodejs.org/). O WebView2 Runtime já vem no Windows 11.
2. Baixe `FrameForge-v3.1.0-win-x64.zip` na aba [Releases](https://github.com/Paulothedeveloper/FrameForge-showcase/releases/latest) e confira o `SHA256SUMS.txt`.
3. Extraia e execute `FrameForge.exe --install`.

Requisito: Windows 7, 10 ou 11, 64 bits.

## Recursos

- **Mede antes de mexer:** Lê processador, GPU, memória, disco e estabilidade em modo somente leitura e pula o que não é seguro.
- **Módulos reversíveis:** Simule o plano, aplique e exporte ou importe seus perfis em JSON. Cada módulo mostra se tem volta.
- **Diário com rollback:** Toda mudança reversível guarda o estado anterior para desfazer na ordem certa.
- **Debloat e Apps (WinGet):** Remova apps seguros e instale ou atualize ferramentas oficiais pelo WinGet.
- **Rede, DNS e shaders:** Troque o DNS em um clique, gerencie a inicialização e limpe caches de shaders.
- **Overlay de FPS:** FPS, 1% Low e frametime via ETW do Windows, sem injeção de DLL, com benchmark em CSV.

## Privacidade

Tudo roda localmente em `127.0.0.1`. Nenhum dado da máquina é enviado e o histórico fica só no seu computador.

## Sobre as imagens

- Capturas reais do app (versão 2.10.0 visível no canto da tela).
- Identidade visual da vitrine: PauloCodex. A fonte Alça e o logo pertencem ao kit da marca PauloCodex (uso só nesta vitrine); a fonte Onest é OFL (`docs/fonts/OFL.txt`).

---

## English

**FrameForge** is a free Windows 7/10/11 optimizer that measures your machine first, simulates the full plan without touching the system and lets you undo any change with one click. Everything runs locally. Version 3.1.0, requires the .NET 8 Desktop Runtime and Node.js 18+.

- Free. Closed-source: this public repo is only the showcase and the Releases tab.
- Page: <https://paulothedeveloper.github.io/FrameForge-showcase/>
- Contact: contato@paulocodex.com

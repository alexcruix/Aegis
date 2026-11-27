<div align="center">

<img src="src/resources/aegis.svg" alt="Aegis Browser Logo" width="110" height="110" />

# AEGIS BROWSER

### Navegador Nativo em C++20 · Segurança em Camadas · Privacidade Escrita de Raiz

[![Version](https://img.shields.io/badge/version-1.0.0.0-10b981?style=for-the-badge)](LICENSE)
[![Language](https://img.shields.io/badge/C%2B%2B-20-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](#plataforma-e-motor)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20(x64)-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#plataforma-e-motor)
[![Linux](https://img.shields.io/badge/Linux-Futuramente-FCC624?style=for-the-badge&logo=linux&logoColor=black)](#suporte-multiplataforma-futuramente-linux)
[![Binary Size](https://img.shields.io/badge/executável-4.02%20MiB-238636?style=for-the-badge)](#arquitetura-em-números)
[![License](https://img.shields.io/badge/Licença-PolyForm%20Strict%201.0.0-d97706?style=for-the-badge)](LICENSE)

<br />

> **«Navegador nativo em C++20 com motor Chromium WebView2 e camada de privacidade escrita de raiz.»**  
> **«Nada sai do computador para servidores da marca: o Aegis não tem servidor próprio.»**

</div>

---

## Visão Geral

O **Aegis Browser (`1.0.0.0`)** é um navegador nativo para Windows, escrito inteiramente em **C++20** sobre uma casca **Win32/GDI** de alta eficiência. Ele combina a compatibilidade web moderna do motor **Chromium (via WebView2)** com uma arquitetura própria de **privacidade, nó de saída de rede, correio criptografado, agenda e estúdio de criação gráfica** — operando **100% localmente**, sem nuvem proprietária, sem rastreamento e sem servidores intermediários da marca.

Enquanto navegadores convencionais distribuem centenas de megabytes apenas para a interface básica e mantêm conexões constantes de telemetria em segundo plano, o **Aegis** entrega **92.934 linhas de C++20** compiladas em um único executável nativo de **4,02 MiB**, capaz de operar uma página real em **Modo Leve com apenas 34,3 MiB de RAM**.

---

## Por Que o Aegis se Destaca

- **Modo Leve vs. Modo Completo na Mesma Máquina:** Medido em **34,3 MiB de RAM** no modo leve (sem processos de motor separados) contra **468,4 MiB** no modo completo na mesma página real.
- **Nó de Saída Próprio com DNS-over-HTTPS Nativo:** Proxy **SOCKS5 efêmero local** + resolvedor **DoH** integrado, aplicando lista de negação diretamente no `CONNECT` e `MAP * ~NOTFOUND` para bloquear resoluções fora do nó.
- **Personas Coerentes por Aba (Sem Desativar o Sandbox):** Emulação completa de identidade por aba (*Safari/macOS*, *Chrome/Windows*, *Edge/Windows*, *Android* ou *Aegis/1.0*) alinhando User-Agent, idioma, plugins, `navigator`, WebGL, bateria e `enumerateDevices` com os definidores nativos do motor real — mantendo os processos de contentor de sandbox ativos em **8/8 execuções de teste**.
- **Correio Nativo com OAuth 2.0 + PKCE em Aba Real:** Cliente **IMAP (993) / POP3 / SMTP (587 STARTTLS)** com TLS 1.2/1.3 via Schannel (sem qualquer opção de ignorar certificados no código) e fluxo OAuth realizado em uma aba real do próprio navegador, suportando **MFA, Smart Card e Acesso Condicional**.
- **Estúdio Gráfico & Produtividade Embutidos:** **7 painéis laterais** (em modo gaveta ou aba), calendário completo e um **Estúdio de Design com 121 layouts prontos**, camadas, desenho livre, múltiplas páginas e exportação vetorial/raster (`PNG`, `SVG`, `.json`, `.acstc`).

---

## Plataforma e Motor

| Item | Especificação Técnica |
| :--- | :--- |
| **Motor de Renderização** | WebView2 (Chromium/Edge), hospedado por uma casca Win32 própria |
| **Linguagem & UI** | C++20, COM, Win32/GDI nativo no chrome da janela |
| **Rede da Aplicação** | WinHTTP nativo com cookies, POST, HTTP/2, cache e TLS 1.2/1.3 (Schannel) |
| **Sistema Operacional** | Windows 10 (build 19041+) e Windows 11 (testado até build 26100 / 24H2) |
| **Sistemas Futuros** | **GNU/Linux** (planejado no Roadmap) e demais plataformas registradas na [LICENSE](LICENSE) |
| **Idiomas** | Português (`pt-BR`) e Inglês (`en-US`) |
| **Tamanho do Executável** | **4,02 MiB** (`aegis.exe`) |
| **Perfil de Dados Medido** | ~98 MB (incluindo cache, sessões isoladas e projetos do estúdio) |

---

## Arquitetura em Números

Métricas extraídas diretamente da árvore de código-fonte da versão `1.0.0.0`:

| Métrica de Engenharia | Valor Medido |
| :--- | :--- |
| **Ficheiros de Código C++** | **373** arquivos (`.cpp` / `.hpp` / `.c` / `.h`) |
| **Linhas de Código** | **92.934** linhas |
| **Módulos de Arquitetura** | **25** (`core`, `engine`, `ui`, `security`, `services`, `mail`, `crypto`, `sandbox`, `storage`, `sync`, `identity`, `intelligence`, `ipc`, `platform`, `web3`, `web4`, `resources`, `util`, etc.) |
| **Rotas Internas `acstc://`** | **178** rotas nativas protegidas por portão de comando |
| **Painéis Laterais Integrados** | **7** (*Aegis Agenda*, *Aegis Mail*, *Aegis Mensagens*, *Aegis Notes*, *Aegis Player*, *Aegis Pulse*, *Aegis Relógio* — todos em modo gaveta e modo aba) |
| **Funcionalidades Catalogadas** | **34** (4 concluídas, 30 em expansão contínua) |
| **Definições Ajustáveis** | **60** controles visíveis na interface (**91** chaves no ficheiro de configuração) |
| **Contentores de Isolamento** | **16** contentores independentes por aba |

---

## Desempenho Medido (Benchmarks Reais)

Medições realizadas em máquina real comparando os modos de operação do **Aegis Browser**:

| Cenário Avaliado | Resultado Medido |
| :--- | :--- |
| **Modo Leve (página real)** | **34,3 / 34,4 MiB de RAM** *(sem processos de motor separados)* |
| **Modo Completo (mesma página)** | **468,4 / 467,0 MiB de RAM** *(8 processos ativos)* |
| **Arranque (privacidade desligada)** | **1.165 – 1.276 ms** |
| **Arranque (privacidade ligada)** | **1.351 – 1.410 ms** |
| **Custo do diagnóstico verboso** | **3,2 – 3,8 ms** por linha de registo |

---

## Segurança em Profundidade

O escudo do **Aegis** opera em múltiplas camadas independentes antes, durante e após cada navegação:

- **Veredito por URL em Tempo Real:** Cada requisição de navegação passa pelo motor de políticas e recebe um veredito explícito (`ALLOW` ou `NEGADO`), registrando em log dedicado qual camada tomou a decisão.
- **Defesa Ativa contra Ameaças Web:** Bloqueio integrado de anúncios, trackers e scripts publicitários (`AdBypassIntel`), guarda contra links maliciosos e detecção heurística de padrões de phishing (`VirtualWall` / `Phish Wall`).
- **Blindagem Financeira e Documental:** Proteção automática de rede bancária (`BankingProtectionGuard`) e escudo de privacidade para documentos (`DocumentPrivacyShield`).
- **Isolamento Efêmero de Alto Nível:** Modo privado sem rastros locais (*Ghost Mode*), janela isolada de segurança máxima (*Fortress Window*) e *Login Isolado* por aba.
- **Limpeza Forense com Salvaguarda:** Limpeza completa de sessão com preservação seletiva de identidade e registro auditável de atividade.
- **Endurecimento de Processo (Hardening):** Mitigações nativas de processo Win32, barreiras de sandbox (`ProcessBarrier` / `AppContainerBarrier`) e verificador criptográfico de atualizações (`UpdateVerifier`).
- **Logs com Redação Automática de Segredos:** O sistema de diagnóstico sanitiza e oculta automaticamente senhas, códigos e tokens **no exato ponto de escrita**, impedindo vazamento acidental em arquivos de log.

---

## Privacidade, Rede e Identidade

```
[ Aba / Persona Isolada ]
          │
          ▼
[ Nó de Saída Local Aegis (SOCKS5 Efêmero) ]
          ├──► Bloqueio de Telemetria no CONNECT (Contagem de Negados / Reencaminhados)
          ├──► Resolutor DNS-over-HTTPS (DoH) Nativo
          └──► Regra MAP * ~NOTFOUND (Impede vazamento DNS fora do nó)
```

- **Nó de Saída Próprio:** Proxy SOCKS5 efêmero local combinado com resolvedor **DNS-over-HTTPS (DoH)** nativo. Destinos de telemetria conhecidos são recusados diretamente na instrução `CONNECT`, com contadores auditáveis de pacotes negados e reencaminhados.
- **Personas por Aba com Sinais Coerentes:** Cada aba pode assumir uma persona completa (*Safari/macOS*, *Chrome/Windows*, *Edge/Windows*, *Android Mobile* ou *Aegis/1.0*), mantendo total coerência entre `User-Agent`, idioma, plugins, propriedades do `navigator`, renderizador WebGL, API de bateria, `enumerateDevices` e *getters/setters* nativos idênticos aos do motor real.
- **Sandbox Intacto em Todas as Personas:** Diferente de soluções que reduzem o isolamento para injetar scripts de spoofing, o Aegis mantém os processos de contentor do sandbox ativos em **100% das execuções (8/8 testes verificados)**.

---

## Suíte Nativa Integrada

### 1. Aegis Mail — Correio Criptografado Nativo
- **Protocolos Seguros:** **IMAP** com porta `993` forçada, **POP3** e **SMTP** na porta `587` com `STARTTLS` obrigatório antes da autenticação.
- **TLS Estrito via Schannel:** Suporte exclusivo a **TLS 1.2 e TLS 1.3** nativo do Windows; **não existe no código nenhuma opção para ignorar certificados inválidos**.
- **OAuth 2.0 + PKCE em Aba Real:** A autenticação ocorre dentro de uma aba real do próprio Aegis — suportando nativamente **MFA, cartão inteligente (Smart Card) e políticas de Acesso Condicional**, pois o provedor interage com o navegador completo.
- **Privacidade de Protocolo (RFC 2971):** A identificação do cliente via comando `ID` (RFC 2971) só é transmitida **após** a conclusão da autenticação.
- **Cofre Local:** Credenciais seladas via **DPAPI** do Windows e suporte opcional a **EFS** (*Encrypting File System*) no diretório do perfil.

### 2. Aegis Agenda, Diário & Estúdio de Design
- **Calendário Completo:** Gestão de compromissos com categorias, cores personalizadas, alarmes por sessão isolada e rascunhos diários automáticos.
- **Busca Instantânea:** Pesquisa de trabalhos e registros por nome de projeto ou data.
- **Estúdio de Design com 121 Layouts Prontos:**
  - Sistema completo de camadas (*layers*), marcas, fundos e múltiplas páginas;
  - Upload local de imagem e áudio, desenho livre, histórico de ações (*undo/redo*), definição de resolução e nome do projeto;
  - **Exportação Profissional:** Imagem `PNG`, arquivo de projeto editável (`.json` / `.acstc`), caminho vetorial interoperável em **`SVG`** e impressão direta a partir de qualquer página.

### 3. Os 7 Painéis Laterais (Modo Gaveta ou Modo Aba)
1. **Aegis Agenda** — Compromissos, rascunhos diários e lembretes.
2. **Aegis Mail** — Caixa de entrada unificada IMAP/POP3/SMTP/OAuth2.
3. **Aegis Mensagens** — Comunicação rápida e hub P2P.
4. **Aegis Notes** — Anotações persistentes lado a lado com a navegação.
5. **Aegis Player** — Reprodutor de mídia e música local em diretório isolado.
6. **Aegis Pulse** — Leitor privado de feeds RSS/Atom sem rastreadores.
7. **Aegis Relógio** — Alarmes isolados, temporizadores e relógio mundial.

---

## Persistência Local e Formato de Dados

Todos os dados pertencem exclusivamente ao usuário e permanecem gravados localmente no perfil, em formatos transparentes e auditáveis:

| Dado Armazenado | Ficheiro Local | Formato Técnico |
| :--- | :--- | :--- |
| **Compromissos** | `calendar_events.dat` | Uma linha por evento (7 campos estruturados) |
| **Rascunhos da Agenda** | `calendar_drafts.dat` | Texto indexado por dia |
| **Projetos & Diário** | `diary/AAAA-MM-DD.html` | JSON estruturado (versão, data, nome, marca, zoom e páginas) |
| **Alarmes** | `isolated/alarms/alarms.dat` | Persistência isolada por sessão |
| **Definições** | `settings.dat` | Par `chave=valor` (91 chaves suportadas) |
| **Sessões de Janelas** | `*.ws` | Estado de *workspace* individual por janela |
| **Cofre de Senhas** | `vault.dat` / `vault_pin.seal` | Blob criptografado DPAPI + chaves rotativas |

---

## Compilação e Execução (Windows)

### Pré-requisitos
- **Sistema Operacional:** Windows 10 (build 19041+) ou Windows 11 x64
- **Toolchain:** Visual Studio 2022 (MSVC C++20) e CMake 3.24+
- **Runtime:** Microsoft Edge WebView2 Runtime

### Build Rápido

```powershell
# 1. Configurar o projeto (x64)
cmake -B build -G "Visual Studio 17 2022" -A x64

# 2. Compilar o executável principal em modo Release
cmake --build build --config Release --target aegis

# 3. Executar o Aegis Browser
.\build\src\Release\aegis.exe
```

Ou utilize os scripts automatizados em `scripts/`:
- `.\scripts\build-release.ps1` — Compila o navegador e executa a suíte de auditoria de segurança (`security_audit_test`).
- `.\scripts\create-package.ps1` — Gera o pacote `.zip` distribuível em `dist\`.
- `.\scripts\install-aegis.ps1` — Instala o navegador no perfil local do usuário com atalhos oficiais.

---

## Suporte Multiplataforma (Futuramente Linux)

Atualmente, o **Aegis Browser `1.0.0.0`** encontra-se finalizado e otimizado para **Microsoft Windows (Windows 10 e Windows 11 x64)**.

O desenvolvimento da versão nativa para **GNU/Linux** (incluindo pacotes para Debian/Ubuntu, Fedora/RHEL, Arch Linux, AppImage e Flatpak), bem como a expansão futura para os demais sistemas operacionais previstos nos termos do projeto, **será disponibilizado futuramente** conforme o [ROADMAP.md](ROADMAP.md).

---

## Licença PolyForm Strict 1.0.0, Proteção Contra Cópia/Plágio e Registro de Tecnologias

Este projeto é distribuído sob a licença **[PolyForm Strict License 1.0.0](https://polyformproject.org/licenses/strict/1.0.0)** combinada com o **Registro Integral de Tecnologias e Marca da ACSTCLab** — consulte o arquivo **[LICENSE](LICENSE)** para o texto jurídico oficial completo em inglês e português.

- **O que a PolyForm Strict 1.0.0 Permite:** Uso pessoal não comercial, auditoria de segurança, estudo técnico e desenvolvimento de melhorias enviadas exclusivamente de volta ao criador original (**ACSTCLab**).
- **O que a PolyForm Strict 1.0.0 PROÍBE Estritamente:**
  1. **Proibição de Redistribuição e Cópia:** Ninguém pode redistribuir cópias deste programa (código-fonte ou binário) a terceiros;
  2. **Proibição de Forks Redistribuíveis, Clones e Derivados:** É proibido distribuir versões modificadas, forks ou clones a terceiros;
  3. **Proibição de Plágio, Rebranding e Uso Comercial:** É terminantemente proibido plagiar, trocar o nome/marca/ícone (*rebranding*), ocultar autoria, utilizar comercialmente ou reivindicar criação própria sobre o **Aegis Browser** ou qualquer uma de suas tecnologias originais registradas no [LICENSE](LICENSE) (com amparo na Lei do Software nº 9.609/1998, Lei de Direitos Autorais nº 9.610/1998, Convenção de Berna e Tratado da OMPI/WIPO).
- **Marca e Nome Oficial Registrado:** **Aegis** (*Aegis Browser* / *ACSTCLab Browser — Aegis*) e seu emblema oficial são de titularidade e autoria exclusiva da **ACSTCLab**.
- **Sistemas Operacionais Registrados nos Termos de Licença:**
  - **Microsoft Windows** *(Disponível hoje — Windows 10/11)*
  - **GNU/Linux** *(Futuramente — todas as distribuições e formatos)*
  - **Apple macOS, Android, Apple iOS/iPadOS e Sistemas BSD** *(Expansões futuras registradas)*

---

<div align="center">

**Aegis Browser 1.0.0.0** · Desenvolvido por **ACSTCLab**  
*Leve. Inteligente. Protegido. 100% Local.*

</div>

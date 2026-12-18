<div align="center">

# YouCLI

**Assistente de código com IA para Windows e Linux, com vários provedores e modelos.**

[**⬇️ Baixar a versão mais recente**](https://github.com/Designardev/youcli/releases/latest)

Versão beta · gratuito

</div>

## O que é

Um app de desktop em que a IA lê, explica e altera o seu projeto, sempre pedindo permissão antes de modificar arquivos ou rodar comandos.

- **Vários provedores de IA:** modelos grátis do OpenCode, NVIDIA, Google Gemini, Groq, Cerebras, OpenRouter, Mistral, Claude, OpenAI, DeepSeek, Ollama e qualquer serviço compatível com a API da OpenAI.
- **Cada conversa com seu modelo e sua pasta**, ou sem pasta, só para conversar.
- **Repositórios do GitHub, com até 5 contas:** edite direto no GitHub (modo Remoto) ou baixe uma cópia e envie quando quiser.
- **Contexto principal e auxiliar:** a pasta do seu PC é a principal; repositórios e outras pastas entram como apoio, na mesma conversa.
- **Central de Conectores:** GitHub, Cloudflare e Zero Trust, Coolify, Hostinger, Docker, SSH, SQLite, PostgreSQL, MySQL, MariaDB, MongoDB, Redis, Elasticsearch, Sentry, Postman, npm, Hugging Face, n8n, Notion, Playwright e Pesquisa na web. Bancos, SSH e Elasticsearch começam em somente leitura.
- **MCPs e Skills:** Context7, Serena, ou o que você colar em JSON. Skills (Caveman, depuração sistemática, verificação antes de concluir e desenvolvimento guiado por testes) carregam só quando a IA precisa.
- **Inteligência:** economia de saída das ferramentas, modelo diferente por tarefa, descrição de imagens por outro modelo, medidor de contexto por conector, pesquisa na web e memória global de preferências. Tudo opcional e desligado por padrão.
- **Imagens na conversa:** cole um print com Ctrl+V ou arraste o arquivo. Etiquetas mostram o que cada modelo aceita.
- **Troca de modelo quando a cota acaba**, sem perder a conversa.
- **Atualização com um clique.**

## Instalar no Windows

1. Baixe o arquivo `YouCLI-Setup-x.y.z.exe` em [**Releases**](https://github.com/Designardev/youcli/releases/latest).
2. Execute. Como o instalador ainda não é assinado, o Windows pode mostrar o aviso do SmartScreen: clique em **Mais informações → Executar assim mesmo**.
3. Na primeira abertura, ative os modelos grátis ou cole a sua chave de API.

Baixe **somente desta página**. Este é o único lugar oficial de distribuição.

**Requisitos:** Windows 10 ou 11 de 64 bits (testado no Windows 11), cerca de 600 MB livres e internet. O modo **Baixar** dos repositórios usa o [Git](https://git-scm.com).

## Instalar no Linux (beta)

Para computadores **Intel ou AMD de 64 bits**. Baixe o arquivo em [**Releases**](https://github.com/Designardev/youcli/releases/latest).

**Fedora (KDE e outras edições):**

```bash
sudo dnf install ./YouCLI-x.y.z-x86_64.rpm
```

Depois abra **YouCLI** pelo menu de aplicativos.

**Outras distribuições (AppImage):**

```bash
chmod +x YouCLI-x.y.z-x86_64.AppImage
./YouCLI-x.y.z-x86_64.AppImage
```

A versão Linux é nova: o `.rpm` foi testado automaticamente no Fedora 45, sem ambiente gráfico real, e o AppImage ainda não foi testado. Para guardar chaves no app, é preciso um cofre de senhas ativo (KWallet no KDE ou GNOME Keyring). Encontrou um problema? [Abra uma Issue](https://github.com/Designardev/youcli/issues/new) informando a distribuição e o ambiente gráfico.

## Privacidade

Chaves, conversas e configurações ficam no seu computador, e as chaves são criptografadas pelo sistema. O que você envia a um modelo é tratado pelas regras do fornecedor dele. Os modelos grátis podem usar o conteúdo para melhorar o serviço: não envie segredos a eles.

A IA pode errar. Revise antes de permitir uma alteração e mantenha cópias de segurança.

## Sugestões e problemas

Abra uma [**Issue**](https://github.com/Designardev/youcli/issues/new). O botão **Enviar sugestão** do app leva para o mesmo lugar.

## Apoie o projeto

O YouCLI é gratuito. Se ele te ajuda, apoie com um Pix de qualquer valor.

**Chave Pix (CNPJ):** `70437026000187`

## Titular

**O YouCLI é um projeto que pertence a EVANDRO ROBERTO GONSALVES DE ANDRADE LTDA**
DESIGNAR CREATIVITY TECNOLOGIA E CONSULTORIA
CNPJ 70.437.026/0001-87

Uso gratuito sujeito aos [Termos de uso e licença](LICENCA.md). É proibido modificar ou redistribuir sem autorização. Componentes de terceiros seguem as próprias licenças: [avisos](AVISOS-DE-TERCEIROS.txt).

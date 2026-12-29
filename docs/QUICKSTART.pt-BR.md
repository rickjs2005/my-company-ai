# Comece com My Company AI

[English README](../README.md) · [Referência de todas as telas](README.pt-BR.md)

Monte sua própria equipe de IA para operações de conteúdo em uma aplicação local no Windows. Os agentes usam a sua sessão do Claude Code (e, opcionalmente, Codex nas reuniões). O aplicativo não é o modelo de IA: os modelos executam no provedor, exigem conexão e estão sujeitos ao seu plano. A interface está em português. Não há publicação automática.

## 1. Explore uma demonstração sem conectar IA

Você precisa de Git, Node.js 24 e pnpm 10.33.4. No PowerShell:

```powershell
git clone https://github.com/rickjs2005/my-company-ai.git
cd my-company-ai
pnpm install --frozen-lockfile
pnpm dev:web
```

Mantenha o terminal aberto e visite:

- [Escritório](http://127.0.0.1:5173/scene.html) — avatar, funcionários e câmera.
- [Painel](http://127.0.0.1:5173/panel.html) — conversas, permissões e tarefas de exemplo.
- [Arquivos](http://127.0.0.1:5173/files.html) — explorador com dados simulados.

Estas páginas são playgrounds, não agentes trabalhando. Elas exibem um aviso de demonstração e não precisam do serviço local, login de IA ou redes sociais. Encerre com Ctrl+C.

## 2. Instale o aplicativo real no Windows 11

Verifique os requisitos (Git, Node.js 24, pnpm 10.33.4 e Claude Code instalado/autenticado):

```powershell
git --version
node -v
pnpm -v
claude auth status
```

Se for preciso instalar a versão fixada do pnpm, use `npm install -g pnpm@10.33.4`. Você também pode testar o Codex CLI se quiser usar ChatGPT nas reuniões; ele é opcional.

No clone já criado na primeira etapa:

```powershell
pnpm install --frozen-lockfile
if ($LASTEXITCODE -ne 0) { throw 'Falha na instalação.' }
pnpm build
if ($LASTEXITCODE -ne 0) { throw 'Falha no build.' }
.\start-hq.cmd
```

Caso ainda não tenha clonado, clone e entre na pasta primeiro. Não duplique uma instalação existente. Se a porta padrão estiver ocupada, defina `$env:MILWEB_HQ_PORT = "4790"` antes de abrir.

Na primeira abertura, escolha o nome da sua empresa. O aplicativo salva a configuração localmente. Os perfis Aurora e Tuco Dev são marcas fictícias de exemplo, não contas conectadas nem o nome que você escolheu.

## 3. Faça a primeira tarefa

1. Acesse **Ajustes → Conexões** e confira a autenticação do Claude Code.
2. Prepare a sala Social Media com o cartão correspondente na tela.
3. Cole um [pedido de teste](examples.md) em **O que vamos criar?**.
4. Acompanhe a tarefa e revise as permissões solicitadas.
5. Abra **Mesa**, leia a entrega, aprove ou peça ajustes. Aprovar um conteúdo não o publica.

Comece com textos de exemplo e arquivos não sensíveis. A execução usa o seu plano de IA. Não ative integrações externas para experimentar a interface.

## 4. Segurança, atualização e ajuda

- O aplicativo escuta apenas em loopback, mas os agentes executam como seu usuário Windows; não é um sandbox. Restrinja os arquivos e permissões que concede. Não exponha o serviço na internet ou compartilhe o token de acesso.
- Encerre em **Ajustes → Conexões → Encerrar HQ** antes de atualizar. Consulte o [README principal](../README.md#update).
- Se não abrir, rode `.\start-hq.cmd --janela` para diagnóstico. Não envie logs completos, tokens nem dados privados.
- Para relatar bugs sem dados sensíveis, use [Issues](https://github.com/rickjs2005/my-company-ai/issues/new/choose). Para vulnerabilidades, siga [SECURITY.md](../SECURITY.md).

A aplicação está em desenvolvimento inicial; não promete publicação automática, editor de vídeo completo ou suporte a outros sistemas operacionais. Leia as [limitações](../README.md#limitations) antes de usar para produção.

# Billie Jean — Structural Analysis

Ensaio multimídia de análise estrutural de *Billie Jean* (Michael Jackson, 1982), por Solomon Von Herclestein — Yield · The Chronicles of Financial Markets.

## Estrutura

```
index.html                  ← site publicável (Cloudflare Pages); autocontido
ideia/                      ← tese, roteiro de vídeo, prompt e rascunho de thumbnail
raciocinio/                 ← como a análise foi construída + checklist de verificação
modelos-html/               ← versões do HTML, diagramas PNG e script gerador
```

## Deploy (Cloudflare Pages)
1. pages.cloudflare.com → Create project → Connect to Git → este repositório
2. Framework preset: None · Build command: vazio · Output directory: `/`
3. Deploy

`index.html` é cópia de `modelos-html/billie_jean_published.html`. Os diagramas estão embutidos em base64 e o áudio é sintetizado no navegador (Web Audio API).

## Diagramas
`modelos-html/diagramas/` contém os PNGs usados no site (rótulos em inglês). `modelos-html/scripts/generate_diagrams.py` gera uma versão equivalente com rótulos em português (`pip install Pillow && python generate_diagrams.py`); não é idêntica pixel a pixel aos PNGs publicados.

**Antes de divulgar, leia `raciocinio/verificar_antes_de_publicar.md`.**

## Aviso operacional — atualizações ao RANDY

**Atenção à inteligência artificial, agente ou operador que atualizar este repositório:** toda alteração relevante realizada aqui deve também ser encaminhada ao RANDY, repositório central de preservação, conforme o protocolo de integração vigente.

Ao concluir cada atualização:
1. Registrar a origem (repositório, branch, commit SHA, data/hora e arquivos alterados).
2. Verificar se existe no RANDY a pasta/réplica correspondente a este repositório; conferir o estado atual e os commits anteriores já preservados.
3. Encaminhar a atualização elegível ao RANDY, preservando histórico, proveniência e integridade, sem sobrescrever versões anteriores.
4. Registrar divergências, lacunas e falhas; não declarar sincronização concluída sem confirmação da preservação no RANDY.
5. Não enviar segredos, credenciais, dados pessoais ou material sigiloso sem autorização e classificação adequadas. Não realizar alterações destrutivas.

A atualização no README ou no GitHub não substitui o envio ao RANDY. Se a integração automática não estiver disponível, registrar a pendência e não afirmar que o envio ocorreu. Fluxo previsto: repositório → RANDY → Vault2ger → RAG/Conselheiro.

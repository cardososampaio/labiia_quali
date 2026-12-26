# Instruções para agentes de IA neste repositório (`labiia_quali`)

Veja também [`AGENTS.md`](AGENTS.md).

## Manuais em PDF e botões de download — NÃO REMOVER

As versões em PDF do manual oficial do **labiia_quali** (português, espanhol e inglês) e todos os botões/links de download adicionados ao site foram produzidos em conjunto com o autor do projeto (**Rafael Cardoso Sampaio**) e **explicitamente aprovados por ele**.

**Regra permanente:** nunca apague, remova ou sobrescreva sem preservar os seguintes arquivos, estilos e links ao atualizar ou regenerar o site/manual:

1. **Arquivos PDF oficiais:**
   - `manual/manual-labiia-quali-0.5.3.pdf` (Português)
   - `manual/es/manual-labiia-quali-0.5.3-es.pdf` (Espanhol)
   - `manual/en/manual-labiia-quali-0.5.3-en.pdf` (Inglês)
2. **Estilos CSS dos botões de PDF:**
   - Em `manual/manual.css`: classes `.baixar-manual-acao`, `.botao-pdf` e `.botao-pdf-lateral` (e suas regras `@media`).
3. **Botões e links de download nas páginas HTML:**
   - **Landing pages:** `index.html`, `es/index.html` e `en/index.html` — bloco `.acoes` na seção `#manual` e item da lista `.lista-links` na seção `#baixar`.
   - **Páginas iniciais do manual:** `manual/index.html`, `manual/es/index.html` e `manual/en/index.html` — botão principal `.baixar-manual-acao` / `.botao-pdf` logo após o parágrafo `.lead`.
   - **Barra lateral de todas as páginas do manual:** todas as 18 páginas de `manual/*.html`, `manual/es/*.html` e `manual/en/*.html` — botão `.botao-pdf-lateral` logo abaixo da busca (`#resultados-busca`) e antes de `<p class="rotulo">manual</p>`.

Se um script gerador de HTML do manual for executado no futuro, garanta que esses arquivos PDF, estilos CSS e botões de download sejam preservados (ou atualizados apenas quando uma nova versão dos PDFs for explicitamente solicitada e aprovada pelo autor).

**Lembrete ao atualizar os manuais:** sempre que os manuais online forem atualizados (nova versão, novas páginas ou alterações de conteúdo), lembre explicitamente o usuário de atualizar também os arquivos PDF correspondentes (PT, ES e EN), observando que os PDFs foram produzidos originalmente no **Antigravity**.

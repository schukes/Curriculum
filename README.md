# Gerador de Currículo

**Versão 1.0 · 18/12/2026** (a mesma versão aparece no rodapé da página — confira depois de publicar).

Monte seu currículo direto no navegador, sem cadastro:

- Pré-visualização ao vivo enquanto você preenche
- Três modelos: Moderno (com foto e cor), Clássico e Simples (ATS, para robôs de triagem)
- Exemplos prontos de objetivo e experiência por área
- Checagem antes de enviar: nota de completude, e-mail/telefone inválidos, datas invertidas
- PDF com texto selecionável (robô de vaga consegue ler), ajuste para uma página
- Botão para copiar o texto e colar em site de vaga
- Salvamento automático **só no aparelho** de quem usa — nada é enviado para servidor
- Exportar/importar cópia de segurança em arquivo (`.json`)
- Instalável como aplicativo (PWA) e abre offline depois da primeira visita

> Atenção: os dados preenchidos ficam apenas no aparelho de cada pessoa (não sincronizam
> entre celular e computador). Para trocar de aparelho, use **Exportar cópia** e depois
> **Importar** no outro. A geração do PDF usa uma biblioteca carregada da internet na
> primeira vez; depois ela fica guardada no aparelho para uso offline.

## Arquivos (9, todos na raiz do repositório)

| Arquivo | Para que serve |
|---|---|
| `index.html` | A página do gerador (formulário, pré-visualização e PDF) |
| `manifest.webmanifest` | Dados para instalar como aplicativo |
| `sw.js` | Faz abrir offline depois da primeira visita (cache `gerador-curriculo-v1`) |
| `icon-192.png` | Ícone do aplicativo |
| `icon-512.png` | Ícone grande do aplicativo |
| `icon-maskable-512.png` | Ícone adaptável (Android) |
| `apple-touch-icon.png` | Ícone para iPhone/iPad |
| `README.md` | Este arquivo |
| `.nojekyll` | Evita processamento desnecessário no GitHub Pages |

## Publicar no GitHub Pages

1. Crie um repositório novo no GitHub (por exemplo, `gerador-de-curriculo`). Se ele for
   público, qualquer pessoa pode ver e copiar estes arquivos — os dados preenchidos por
   quem usa **não** vão para o repositório, ficam só no aparelho da pessoa.
2. Descompacte o zip e envie os **9 arquivos soltos na raiz** do repositório
   (botão **Add file → Upload files**). Não envie a pasta nem o zip: o `index.html`
   precisa ficar na raiz.
3. Clique em **Commit changes**.
4. Vá em **Settings → Pages** e, em **Build and deployment**, escolha
   **Deploy from a branch**, branch `main` e pasta `/ (root)`. Salve.
5. Espere a aba **Actions** ficar verde e abra o endereço publicado
   (`https://SEU-USUARIO.github.io/gerador-de-curriculo/`).
6. Confira no rodapé da página: **Versão 1.0 · 18/12/2026**. Se aparecer outra coisa,
   você subiu arquivos antigos ou o navegador guardou a versão anterior
   (recarregue com Ctrl+Shift+R no computador).

## Instalar como aplicativo

- **Android (Chrome):** abra o site → menu ⋮ → **Instalar aplicativo** / **Adicionar à tela inicial**.
- **Computador (Chrome/Edge):** abra o site → ícone de instalar na barra de endereço.
- **iPhone (Safari):** abra o site → **Compartilhar** → **Adicionar à Tela de Início**.

## Atualizar depois

Envie os arquivos novos por cima dos antigos, com os mesmos nomes, e faça o commit.
O GitHub Pages republica sozinho. Quem já instalou recebe a atualização ao abrir
o aplicativo conectado à internet.

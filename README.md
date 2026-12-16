# 🚀 Gerador de Currículo Interativo (HTML & CSS/JS)

Este é um projeto simples e eficiente, implementado em um único arquivo HTML, que permite a criação e personalização de currículos (CVs) de forma dinâmica, com visualização em tempo real e exportação para PDF.

## ✨ Recursos Principais

* **Edição em Tempo Real:** Todos os dados inseridos no painel de controle são instantaneamente atualizados no layout do currículo.
* **Exportação para PDF:** Funcionalidade nativa para gerar o currículo final no formato PDF, otimizado para impressão.
* **Múltiplos Layouts:** Escolha entre modelos de design predefinidos (Moderno, Clássico, Minimalista) para atender a diferentes necessidades.
* **Personalização de Tema:** Capacidade de alterar a cor principal do currículo (primary color) e ativar o **Modo Escuro** apenas no painel de edição (mantendo o CV em papel branco).
* **Persistência de Dados:** Uso de `localStorage` para salvar os dados preenchidos no navegador, permitindo continuar a edição mais tarde.
* **Importação/Exportação JSON:** Facilidade para salvar e carregar os dados do formulário em um arquivo `.json`.

## ⚙️ Tecnologias Utilizadas (Referências)

O projeto é 100% *client-side* (executado no navegador) e utiliza as seguintes tecnologias:

| Tecnologia | Finalidade |
| :--- | :--- |
| **HTML5 & CSS3** | Estrutura e Estilização (incluindo variáveis CSS para temas). |
| **JavaScript (ES6+)** | Lógica de atualização dinâmica e manipulação do DOM. |
| **`html2canvas`** | Biblioteca utilizada para renderizar o conteúdo do CV como uma imagem (pré-processamento para PDF). |
| **`jsPDF`** | Biblioteca de código aberto para gerar e salvar o currículo final no formato PDF. |

## 👨‍💻 Como Utilizar

1.  **Download:** Baixe o arquivo único `Curriculum.html` ou acesse o link https://schukes.github.io/Curriculum/
2.  **Execução:** Abra o arquivo diretamente no seu navegador web (Chrome, Firefox, Edge, etc.).
3.  **Preenchimento:** Preencha os campos no painel lateral de edição.
4.  **Geração:** Clique no botão **"Gerar PDF"** para salvar seu currículo pronto para impressão ou envio.
5.  **Modo Escuro:** Use o *checkbox* no painel de `Personalização e Layout` para ativar o modo escuro no formulário.

---
*Desenvolvido como um projeto prático de desenvolvimento web front-end.*# Curriculum
Modelo de Curriculum para preencher

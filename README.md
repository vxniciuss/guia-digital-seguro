# Guia Digital Seguro

Aplicação web educativa voltada à conscientização intergeracional sobre proteção de dados, prevenção a golpes digitais e segurança da informação, desenvolvida no âmbito da curricularização da extensão do **IFSP — Câmpus Bragança Paulista**.

## Sobre o Projeto

O **Guia Digital Seguro** conecta o conhecimento técnico de desenvolvimento web à ação de extensão comunitária, apresentando orientações práticas adaptadas a diferentes faixas etárias (adolescentes, adultos e idosos), além de atividades interativas para reforçar boas práticas no dia a dia digital.

## Funcionalidades e Páginas

* **`index.html` (Página Inicial):** apresenta o objetivo da ação de extensão, focos de atuação por público-alvo com dicas rápidas expansíveis (`<details>`), etapas do projeto e acesso direto às ferramentas interativas.
* **`quiz.html` (Quiz: Golpe ou Seguro?):** atividade interativa com situações cotidianas de engenharia social, *phishing* e perfis falsos, exibindo feedback e explicação após cada resposta.
* **`simulador.html` (Simulador de Força de Senha):** aplicação em JavaScript que avalia uma senha de exemplo com base em critérios básicos (tamanho mínimo, letra maiúscula, número e símbolo) e alerta sobre senhas comuns, classificando o resultado como **Fraca**, **Média** ou **Forte**.
* **Barra de Acessibilidade:** controles em JavaScript disponíveis nas páginas para aumentar (`A+`) ou diminuir (`A-`) o tamanho da fonte e alternar o modo de **Alto Contraste**.
* **Contato Institucional:** link direto por e-mail (`vinicius.marcos@aluno.ifsp.edu.br`).

## Estrutura de Arquivos

```text
/
├── index.html
├── quiz.html
├── simulador.html
├── style.css
├── README.md
└── img/
    └── logo-ifsp.png
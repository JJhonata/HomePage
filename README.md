# TechParaTodos

Site institucional da ONG **TechParaTodos** — inclusão digital e formação em tecnologia de forma gratuita e acessível.

## Sobre o projeto

Landing page com apresentação dos cursos, depoimentos de alunos e informações de contato. O layout é responsivo e pensado para acessibilidade (WCAG AA).

## Estrutura do projeto

```
HomePage/
├── index.html      # Página principal
├── style.css       # Estilos customizados (cores, menu, acessibilidade)
├── imagens/        # Logo, ilustrações e fotos (Logo.png, Pessoas.png, pessoa1-3.jpg)
└── README.md       # Este arquivo
```

## Tecnologias

- **HTML5** — estrutura semântica
- **Bootstrap 5.3** — grid, componentes e menu responsivo
- **CSS3** — variáveis (cores), focus visível, responsividade
- **Font Awesome 6** — ícones
- **Google Fonts (Inter)** — tipografia
- **VLibras** — tradução para Libras (Gov.br)

## Como rodar

1. Clone ou baixe a pasta do projeto.
2. Coloque os arquivos em um servidor web ou abra o `index.html` direto no navegador.

## Seções do site

| Seção        | Descrição                                      |
|-------------|-------------------------------------------------|
| **Banner**  | Título, texto de impacto e botões de ação       |
| **Cursos**  | Cards: Programação Web, Dados, UX/Design, Lógica |
| **Depoimentos** | Avaliações de ex-alunos com foto e estrelas |
| **Contato** | Rodapé com e-mail, telefone, links e redes      |

## Acessibilidade

- **Skip link** — “Pular para conteúdo principal” para navegação por teclado
- **Contraste** — cores testadas (azul/verde) para leitura confortável
- **Foco visível** — borda laranja ao navegar com TAB
- **VLibras** — widget para tradução em Libras
- **ARIA** — labels em menu, botões e iframe do VLibras
- **Semântica** — uso de `header`, `nav`, `main`, `section`, `footer`

## Personalização

As cores do projeto estão em **variáveis CSS** em `style.css`:

```css
:root {
    --azul: #004080;   /* primária */
    --verde: #2a6f4b;  /* sucesso/destaque */
    --foco: #ffb347;   /* contorno de foco (teclado) */
    --cinza: #2c3e50;  /* texto */
}
```

Alterar esses valores atualiza o tema em todo o site.

## Licença

Projeto de uso educacional / institucional da ONG TechParaTodos.

# Travelgram — Perfil de Viagens

Página de perfil social inspirada em galerias de fotografia e diários de viagem, apresentando informações do viajante, estatísticas de viagens e grade de fotos.

## Captura de Tela

![Página de perfil e galeria de fotos do Travelgram](docs/preview.png)

## Funcionalidades

- **Barra de Navegação**: Logotipo, ícone de busca, links de navegação e miniatura do avatar do usuário.
- **Cabeçalho de Perfil**: Foto de perfil, nome, biografia resumida e lista de informações (localização, quantidade de países visitados e total de fotos).
- **Galeria de Fotografias**: Grade responsiva exibindo 12 registros fotográficos de viagens.
- **Rodapé Institucional**: Direitos autorais e links de termos de uso e política de privacidade.

## Estrutura de Arquivos

| Caminho | Descrição |
| :--- | :--- |
| `index.html` | Estrutura semântica da página com navegação, cabeçalho de perfil, galeria de imagens e rodapé. |
| `styles/index.css` | Arquivo agregador que importa todas as folhas de estilo do projeto. |
| `styles/global.css` | Reset CSS, variáveis de cores e configuração tipográfica. |
| `styles/nav.css` | Estilização da barra de navegação superior. |
| `styles/header.css` | Estilos da seção de apresentação e estatísticas do perfil. |
| `styles/main.css` | Configuração da grade da galeria de fotos. |
| `styles/footer.css` | Estilização do rodapé da página. |
| `styles/utility.css` | Classes utilitárias de alinhamento e espaçamento. |
| `assets/` | Logotipo (`Logo.svg`), foto de perfil (`Profile pic.png`), ícones em `assets/icons/` e 12 fotos de viagem em `assets/images/`. |

## Tecnologias Utilizadas

- HTML5
- CSS3 (Flexbox e CSS Custom Properties)

## Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/LeonardoPick/travelgram.git
```

2. Abra o arquivo `index.html` diretamente no navegador ou inicie um servidor HTTP local:

```bash
python -m http.server 8080
```

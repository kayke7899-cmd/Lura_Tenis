# 👟 Lura Tênis

Site institucional estático de uma loja fictícia de tênis, desenvolvido com **HTML5** e **CSS3 puro**. O projeto tem identidade visual dark com detalhes em verde-neon e foco em estrutura semântica, CSS modularizado e responsividade.

## 📑 Sobre o projeto

A **Lura Tênis** apresenta uma loja de calçados esportivos e urbanos com:

- Página inicial com vitrine de modelos em destaque
- Catálogo com tabela de preços
- Página institucional com conteúdo sobre a marca e reviews em vídeo
- Página de suporte com formulário de contato

## ✨ Destaques técnicos

- Variáveis CSS (`:root`) centralizando cores e o tema visual
- CSS modularizado: um arquivo global e um arquivo específico por página
- Efeitos de hover com `transform` e `box-shadow`
- Layout fluido com `clamp()`, `min()` e `aspect-ratio`
- Suporte a `prefers-reduced-motion` para acessibilidade
- Imagens em WebP na vitrine, buscando arquivos mais leves

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| **HTML5** | Estrutura semântica com `header`, `nav`, `main`, `section`, `footer`, `table` e `form` |
| **CSS3** | Estilização, Flexbox, animações, media queries e layout responsivo |
| **WebP** | Imagens otimizadas da vitrine |
| **VS Code** | Editor utilizado no desenvolvimento |

## 🗂️ Estrutura do projeto

```text
Lura_Tenis/
├── html/
│   ├── index.html       # Página inicial e vitrine
│   ├── produtos.html    # Catálogo e tabela de preços
│   ├── sobre.html       # Página institucional e reviews
│   └── suporte.html     # Formulário de contato
├── css/
│   ├── estilo.css       # Estilos globais e variáveis do tema
│   ├── index.css        # Estilos da página inicial
│   ├── produtos.css     # Estilos do catálogo
│   ├── sobre.css        # Estilos da página institucional
│   └── suporte.css      # Estilos do formulário
├── imagens/             # Imagens utilizadas no site
└── README.md
```

## 🚀 Como executar

Clone o repositório:

```bash
git clone https://github.com/kayke7899-cmd/Lura_Tenis.git
cd Lura_Tenis
```

Depois, abra o arquivo `html/index.html` no navegador.

Se preferir usar um servidor local:

```bash
python -m http.server 8000
```

Em seguida, acesse `http://localhost:8000/html/` no navegador. No Linux e no macOS, use `python3` no lugar de `python`, se necessário.

## 👤 Autor

**Kayke Augusto**

- GitHub: [@kayke7899-cmd](https://github.com/kayke7899-cmd)
- LinkedIn: [Kayke Augusto](https://www.linkedin.com/in/kayke-augusto-473264413)

---

Projeto desenvolvido para fins educacionais.

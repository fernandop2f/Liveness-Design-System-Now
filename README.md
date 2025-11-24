# 🎨 Liveness Design System

<div align="center">

![Version](https://img.shields.io/badge/version-1.0.0-success)
![License](https://img.shields.io/badge/license-MIT-blue)
![React](https://img.shields.io/badge/React-18+-61DAFB?logo=react)

Sistema de design completo e profissional baseado em boas práticas da indústria.

[Documentação](https://fernando021.github.io/Liveness-Design-System-Now) • [Tokens](./tokens/design-tokens.json) • [Exemplos](#-exemplos)

</div>

---

## 📋 Visão Geral

O **Liveness Design System** é um sistema de design escalável inspirado em design systems de referência como **Material Design** (Google), **Carbon** (IBM) e **Polaris** (Shopify).

### ✨ Features

- ✅ **Design Tokens** completos em JSON
- ✅ **Componentes React** prontos para uso
- ✅ **Integração fácil** com Tailwind CSS
- ✅ **Totalmente responsivo**
- ✅ **Acessível** (WCAG 2.1)
- ✅ **Documentação interativa**

---

## 🚀 Quick Start

### Instalação
```bash
# Clone o repositório
git clone https://github.com/fernando021/Liveness-Design-System-Now.git

# Instale as dependências
npm install
```

### Uso Básico
```jsx
import designTokens from './tokens/design-tokens.json';

// Use os tokens no seu código
const Button = () => (
  <button style={{
    background: designTokens.colors.success[500],
    padding: designTokens.spacing[3],
    borderRadius: designTokens.borderRadius.md,
    fontSize: designTokens.typography.fontSize.base
  }}>
    Meu Botão
  </button>
);
```

---

## 🎨 Design Tokens

Todos os tokens estão disponíveis em formato JSON:

- **Cores**: Paletas primárias, sucesso, perigo, aviso e neutras (9 níveis cada)
- **Tipografia**: Fontes, tamanhos (xs → 4xl), pesos e line-heights
- **Espaçamento**: Sistema 8pt grid (0 → 12)
- **Border Radius**: 6 níveis de arredondamento
- **Shadows**: 3 níveis de elevação

[📄 Ver tokens completos →](./tokens/design-tokens.json)

### Exemplo de Uso dos Tokens
```javascript
// Cores
designTokens.colors.primary[500]    // #6b7268
designTokens.colors.success[500]    // #63b668
designTokens.colors.danger[700]     // #e74c3c

// Tipografia
designTokens.typography.fontSize.base    // 14px
designTokens.typography.fontWeight.bold  // 700

// Espaçamento
designTokens.spacing[4]    // 16px
designTokens.spacing[6]    // 24px
```

---

## 🧩 Componentes

### Buttons
```jsx
// 3 variantes: primary, secondary, ghost
// 3 tamanhos: small, medium, large
<Button variant="primary" size="medium">
  Click me
</Button>
```

### Badges
```jsx
// 5 variantes: neutral, success, danger, warning, info
<Badge variant="success">Active</Badge>
```

### Cards
```jsx
<Card title="Título do Card">
  <p>Conteúdo do card aqui</p>
</Card>
```

---

## 💻 Integração com Tailwind CSS
```javascript
// tailwind.config.js
const designTokens = require('./tokens/design-tokens.json');

module.exports = {
  theme: {
    extend: {
      colors: designTokens.colors,
      spacing: designTokens.spacing,
      fontSize: designTokens.typography.fontSize,
      borderRadius: designTokens.borderRadius,
      boxShadow: designTokens.shadows
    }
  }
}
```

Agora você pode usar no seu HTML/JSX:
```jsx
<button className="bg-success-500 px-4 py-3 rounded-md text-base">
  Botão com Tailwind
</button>
```

---

## 📚 Documentação Completa

Acesse a documentação interativa completa em:

**[https://fernando021.github.io/Liveness-Design-System-Now](https://fernando021.github.io/Liveness-Design-System-Now)**

Ou baixe o repositório e abra `docs/index.html` no navegador.

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Veja como contribuir:

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/NovaFeature`)
3. Commit suas mudanças (`git commit -m 'Add: nova feature'`)
4. Push para a branch (`git push origin feature/NovaFeature`)
5. Abra um Pull Request

---

## 📄 Licença

Este projeto está sob a licença **MIT**. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 🙏 Agradecimentos

Inspirado por:
- [Material Design](https://material.io/design) (Google)
- [Carbon Design System](https://carbondesignsystem.com/) (IBM)
- [Polaris](https://polaris.shopify.com/) (Shopify)

---

<div align="center">

⭐ **Se este projeto foi útil, deixe uma estrela!** ⭐

Made with ❤️ by [fernando021](https://github.com/fernando021)

</div>
```

4. No campo "Commit message", escreva: `Update: README with complete documentation`
5. Clique em **"Commit changes"**

---

## ✅ Pronto! Agora seu repositório está assim:
```
Liveness-Design-System-Now/
├── .gitignore
├── LICENSE
├── README.md (✨ novo e profissional)
└── tokens/
    └── design-tokens.json (✨ novo)

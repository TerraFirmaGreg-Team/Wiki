---
title: Exibição de Componentes Wiki
order: 90
---

# Exibição de Componentes Wiki

Esta página é uma sandbox viva para componentes Wiki.  
Adicione novos exemplos de componentes aqui sempre que é introduzida nova funcionalidade.

---

## Incorporação de Receita

Uso mínimo:

```md
<Recipe id="tfg:chemical_bath/ad_astra_blue_flag" />
```

Pré-visualização:

<Recipe id="tfg:chemical_bath/ad_astra_blue_flag" />

---

## Diagrama Mermaid

Saiba mais sobre Mermaid em [https://mermaid.ai/open-source/intro/](https://mermaid.ai/open-source/intro/).

```mermaid
graph TD
  A[You found a bug] --> B{Is it game breaking?}
  B -->|Yes| C["@Pyrite"]
  B -->|No| D["@Pyrite"]
```

---

## Componentes Personalizados

### <GradientText> gradient-text </GradientText>

O componente `GradientText` permite a personalização com propriedades.

```html
<GradientText> 
    Default Gradient
</GradientText>
```

<GradientText from="#00ff00" to="#0000ff"> Cores Personalizadas (Verde para Azul) </GradientText>

```html
<GradientText from="#00ff00" to="#0000ff"> 
    Custom Colors (Green to Blue)
</GradientText>

```

<GradientText dir="to bottom" from="red" to="yellow"> Direção Personalizada (Vermelho para Amarelo) </GradientText>

```html
<GradientText dir="to bottom" from="red" to="yellow"> 
    Custom Direction (Red to Yellow)
</GradientText>

```

<GradientText image="radial-gradient(circle, #fa18cf, #ff7967)"> Tipo Personalizado (Radial) </GradientText>

```html
<GradientText image="radial-gradient(circle, #fa18cf, #ff7967)"> 
    Custom Type (Radial)
</GradientText>
```

---

### <ModernHeader>modern-header </ModernHeader>

```html
<ModernHeader>
    modern-header
</ModernHeader>
```

---

### <ModernHeader fade> modern-header-fade </ModernHeader>

```html
<ModernHeader fade>
    modern-header-fade
</ModernHeader>
```

---
## 2.1 - Apresentação

Os requisitos desse projeto serão melhor explicados no README do projeto. No entanto, em sua grande maioria serão gerenciados pelas Issues. Além disso, como estamos no inicio do projeto não temos uma documentação robusta ainda. Logo esse arquivo está sujeito à alterações futuras com melhores explicações.

## 2.2 - Módulo Cervejeiros

O Módulo Cervejeiros está sendo criado com o foco em trazer análises e disseminar informação sobre os mais variados tipos de cervejas que existem no mundo. Nesse caso, trazendo com sigo, estatísticas dados sobre o assunto.

### 2.2.1 - Conceitos Básicos

Para poder trabalhar com esse módulo você precisa ter noção dos conceitos básicos que envolvem o ramo dos cervejeiros e para que esses conceitos são usados. Vamos começar entendendo melhor as nuancias das cervejas.

#### 2.2.1.1 - Alcohol by Volume (ABV) in Beer

Álcool por volume é uma medida usada para analisar a força da bebida alcóolica, esse é o método usado mundialmente. Ele normalmente é medido através do uso de hidrômetros ou equipamentos similares. Eles tem como objetivo comparar a densidade da água com a densidade da bebida antes e depois da fermentação. Na primeira vez eles servem pra medir o quanto de açúcar existe dentro da bebida. O resultado dessa medida é chamada de Gravidade e pode existem 3 tipos: Original (OG), Especifico (SG) e Final (FG). O calculo usado para definir o ABV será demonstrado a seguir:

```default
ABV = ((( OG - FG) x 1.05) / FG) / 0.79
```

ABV tem sido usado por vários países para definir políticas publicas sobre a venda de bebidas alcóolicas. Em alguns casos se uma bebida estiver sendo registrada como high-point isso significa que a cerveja em questão está com os níveis de álcool acima do permitido para vendas em supermercados ou em outros lugares comuns. Tendo a sua venda permitida apenas em lugares especializados.

As cervejas normalmente variam seu ABV entre 3% a 13%, sendo que valores acima de 4% normalmente são vistas como hight-point.

#### 2.2.1.2 - International Bittering Unit (IBU)

O IBU se refere principalmente 

#### 2.2.2.3 - EBC/SRM

TESTE

### 2.2.X - Bibliografias

- [ABV and IBU explained](https://shorecraftbeer.com/abv-and-ibu-explained/)
- [Alcohol by Volume (ABV) in Beer](https://www.thespruceeats.com/alcohol-by-volume-353204)
- [Homebrewing Basics: What's the Original Gravity of Beer?](https://www.thespruceeats.com/original-gravity-of-beer-353235) - Calculate the OG of Your Brew
- [Beer Styles – IBU Chart Graph (Bitterness Range)](https://www.brewersfriend.com/2009/01/24/beer-styles-ibu-chart-graph-bitterness-range/)
- [What's The Meaning Of IBU?](https://beerconnoisseur.com/articles/whats-meaning-ibu) - These days, IBUs are relatively ubiquitous. But are they more than a Theory of Relativity?
- [IBUS - YOU'VE HEARD ABOUT IBUS IN BEER BEFORE...BUT WHAT IS AN IBU?](https://www.thebrewenthusiast.com/ibus)
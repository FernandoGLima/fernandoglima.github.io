---
title: "[TCC] Monografia"
date: 2026-12-16 12:00:00 -0300
categories: [TCC, Monografia]
tags: [Machine Learning, YOLO, Astronomy, Detecção de Objetos, AI]
description: "Monografia e apresentação do TCC sobre detecção e classificação de galáxias em imagens multibanda do Legacy Survey."
---

## Detecção e Classificação de galáxias em imagens multibanda do Legacy Survey

**Fernando Gouveia Lima**<br>
Orientadora: **Nina Sumiko Tomita Hirata**

Este trabalho investiga como a inclusão da banda fotométrica *i*, próxima ao infravermelho, contribui para a detecção e a classificação de galáxias em imagens dos DESI Legacy Imaging Surveys. A partir de imagens de 1.500 regiões do céu, foram comparadas combinações de bandas, cinco estratégias de fusão e variantes da família YOLO11, utilizando os perfis fotométricos do catálogo Tractor como referência. A análise incluiu métricas por classe, erros de detecção, degradação das bandas e mapas Grad-CAM, permitindo examinar em quais condições a informação adicional favorece a recuperação das galáxias. O cruzamento com o Galaxy Zoo DESI ampliou o estudo para atributos morfológicos, como braços espirais, barras e orientação do disco, avaliando a contribuição das representações aprendidas pelo YOLO para um classificador baseado em ResNet18. Projeções t-SNE e UMAP, buscas por similaridade e seleção de candidatos atípicos complementaram a investigação. Nos experimentos realizados, a banda *i* melhorou o desempenho nas cinco estratégias de fusão, e o YOLO11m com quatro bandas alcançou 75,61% de mAP50 no teste. As representações do detector também contribuíram para a classificação de alguns atributos morfológicos.

## Monografia

Texto completo do projeto.

[Abrir a monografia em PDF]({{ '/assets/pdf/tcc/Monografia.pdf' | relative_url }})

<details>
  <summary>Visualizar a monografia nesta página</summary>
  <iframe
    src="{{ '/assets/pdf/tcc/Monografia.pdf' | relative_url }}"
    title="Monografia — Detecção e Classificação de galáxias em imagens multibanda do Legacy Survey"
    width="100%"
    height="760"
    loading="lazy">
  </iframe>
</details>

## Slides

Apresentação do projeto em PDF.

[Abrir os slides em PDF]({{ '/assets/pdf/tcc/Slides.pdf' | relative_url }})

<details>
  <summary>Visualizar os slides nesta página</summary>
  <iframe
    src="{{ '/assets/pdf/tcc/Slides.pdf' | relative_url }}"
    title="Slides da apresentação do TCC"
    width="100%"
    height="560"
    loading="lazy">
  </iframe>
</details>

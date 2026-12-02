# HEMOBIO UFPA — Simulações 3D Didáticas de Hemoterapia e Doação de Sangue

[![Abrir Laboratório 3D Online](https://img.shields.io/badge/ACESSAR%20SIMULA%C3%87%C3%95ES%203D%20ONLINE-anreren.github.io%2Fbiotec--red-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white)](https://anreren.github.io/biotec-red/#simulacoes-3d)
[![Acessar Site Completo](https://img.shields.io/badge/ABRIR%20SITE%20COMPLETO-HEMOBIO%20UFPA-D90429?style=for-the-badge)](https://anreren.github.io/biotec-red/)
[![Licença Proprietária](https://img.shields.io/badge/Licen%C3%A7a-Propriet%C3%A1ria%20(Todos%20os%20Direitos%20Reservados)-0F172A?style=for-the-badge)](./LICENSE)

> **Acesso direto (redirect para o site publicado):**  
> 👉 **[Ir direto para as Simulações 3D Interativas](https://anreren.github.io/biotec-red/#simulacoes-3d)**  
> 👉 **[Abrir a página inicial completa do projeto](https://anreren.github.io/biotec-red/)**

---

## Finalidade do Projeto

O **HEMOBIO UFPA** é uma plataforma web interativa com foco em **simulações 3D para ensino didático** em Hemoterapia e Biotecnologia, desenvolvida por discentes da **Faculdade de Biotecnologia (ICB/UFPA)** para complementar a apresentação de um banner educativo sobre **doação de sangue em ambiente escolar** (*"Doação de Sangue: O Que os Jovens Pensam?"*).

A proposta central é transformar conceitos microscópicos e laboratoriais — como o fracionamento do sangue por densidade e as reações antígeno–anticorpo — em **modelos 3D manipuláveis em tempo real** no navegador (celular, tablet, notebook ou projetor), facilitando o aprendizado visual durante aulas, feiras científicas e apresentações em escola.

---

## Simulações 3D Didáticas (Foco Principal)

Construídas em **WebGL / Three.js** com rotação 360°, zoom interativo, suporte a toque, rótulos flutuantes e arquitetura modular preparada para novas simulações futuras:

### 1. Simulação 3D de Centrifugação do Sangue
Demonstra visualmente como 1 única doação de sangue é fracionada em componentes capazes de salvar até 4 vidas:
- **Processo em tempo real:** centrífuga refrigerada (`4°C`) com tampa translúcida articulada, visor digital vivo (`RPM`, força centrífuga `× g` e progresso) e rotor basculante que inclina os 4 tubos até `3.500 RPM / 2.000 × g` enquanto ocorre a estratificação por densidade.
- **Inspeção macro 3D do tubo separado:** após a centrifugação (ou pelo atalho **Ir para Resultado Separado**), o tubo graduado surge em destaque com camadas clicáveis, rótulos 3D e botão **Expandir Camadas** (evidenciando inclusive a fina camada `<1%`).
- **Detalhamento didático e utilidade clínica de cada componente:**
  - **Plasma Sanguíneo (~55%):** fração líquida superior rica em proteínas e fatores de coagulação — usado em hemorragias graves, grandes queimaduras e produção de hemoderivados.
  - **Camada Leucoplaquetária / Buffy Coat (<1%):** plaquetas e leucócitos — concentrado de plaquetas essencial para coagulação, pacientes oncológicos/leucemias e dengue hemorrágica grave (com explicação sobre leucorredução).
  - **Concentrado de Hemácias (~45%):** células bicôncavas mais densas no fundo do tubo — restaura o transporte de oxigênio (O₂) em traumas, cirurgias e anemias graves.
  - **Crioprecipitado:** 4º hemocomponente obtido por processamento térmico biotecnológico do plasma, rico em fibrinogênio e Fator VIII.

### 2. Simulação 3D de Compatibilidade Sanguínea (ABO e Fator Rh)
Permite misturar qualquer combinação dos **8 tipos sanguíneos** (**Doador × Receptor**) e observar em escala molecular os efeitos positivos ou adversos da transfusão:
- **Visualização molecular clara:** hemácias bicôncavas com **antígenos de superfície** diferenciados por cor e forma (`▲ Antígeno A`, `● Antígeno B`, `◆ Fator Rh/D`) encontrando **anticorpos em formato "Y"** (`Anti-A`, `Anti-B` e `Anti-Rh`) no plasma do receptor.
- **Resultado Compatível (efeito positivo):** anticorpos não se ligam às hemácias doadoras, que seguem em fluxo laminar saudável garantindo oxigenação segura.
- **Resultado Incompatível (efeito grave):** anticorpos reconhecem e se ligam aos antígenos estranhos, provocando **aglutinação** (formação de grumos celulares) seguida de **hemólise** (rompimento celular com fragmentos e liberação de hemoglobina), acompanhadas da explicação dos riscos clínicos.
- **Atalhos didáticos para demonstração ao vivo:** testes rápidos com 1 clique para *Doador Universal* (`O- ➔ A+`), *Receptor Universal* (`B+ ➔ AB+`), *Incompatibilidade ABO* (`A+ ➔ B+`) e *Incompatibilidade de Fator Rh* (`O+ ➔ O-`).

---

## Funções Educativas Complementares do Site

Além do Laboratório 3D, a página reúne recursos de apoio para a apresentação do banner:

- **Hemoterapia e Biotecnologia (`#tema`):** importância da doação voluntária e papel de tecnologias como Teste NAT (PCR em tempo real), sorologia e soluções conservadoras (`CPDA-1` / `SAG-Manitol`).
- **Mitos e Verdades (`#mitos`):** *flip cards* interativos que desmistificam medos comuns entre jovens (agulha, jejum, fraqueza, tatuagem, menstruação e tipos sanguíneos).
- **Checklist "Posso Doar Hoje?" (`#criterios` / `#simulador`):** pré-avaliação interativa dos 5 requisitos básicos de elegibilidade com barra de progresso.
- **Passo a Passo da Doação (`#etapas`):** linha do tempo em 6 etapas com atalho direto da etapa de processamento para a Centrifugação 3D.
- **Tabela Interativa ABO e Fator Rh (`#compatibilidade`):** seletor rápido de quem doa para quem e de quem recebe, integrado diretamente à simulação 3D de compatibilidade.
- **Vacinação na UFPA (`#vacinacao`):** guia prático sobre campanhas no campus e prazos regulamentares entre vacinação e doação de sangue.

---

## Estrutura do Projeto

| Arquivo | Função |
| --- | --- |
| `index.html` | Interface principal, conteúdo educativo e painel do Laboratório 3D |
| `js/sim-utils.js` | Motor WebGL/Three.js compartilhado, iluminação, controles orbitais/toque e geometrias celulares |
| `js/sim-centrifuge.js` | Simulação 3D de centrifugação do sangue e inspeção interativa dos hemocomponentes |
| `js/sim-compatibility.js` | Simulação 3D de compatibilidade sanguínea ABO/Rh (fluxo seguro, aglutinação e hemólise) |
| `js/sim-controller.js` | Controlador de abas, telemetria, integração entre seções e pausa automática fora de tela |
| `LICENSE` | Licença Proprietária (Todos os Direitos Reservados) |

**Stack:** HTML5, Tailwind CSS, JavaScript estático (sem necessidade de build) e Three.js (WebGL).

---

## Titulares / Equipe Discente Autora

**Universidade Federal do Pará (UFPA) — Instituto de Ciências Biológicas (ICB) — Faculdade de Biotecnologia**

- Renan Alexandre Melo de Almeida
- Adrianny da Silva Lima
- Camilli Gabrielli Melo de Freitas
- Chrystian David Cruz Cruz
- Jamyly da Silva dos Santos
- Maria Luiza Pereira de Morais

---

## Licença

Este projeto é regido por **Licença Proprietária — Todos os Direitos Reservados**.  
É proibido usar, copiar, modificar, hospedar ou redistribuir o código-fonte e as simulações 3D sem autorização prévia por escrito dos titulares. Veja os termos completos em [LICENSE](./LICENSE).

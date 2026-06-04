#  ChargeGrid Intelligence - Sistema de Recarga

Este repositório contém a Prova de Conceito (PoC) do **ChargeGrid Intelligence**, um sistema inteligente de gestão e balanceamento dinâmico para recarga de Veículos Elétricos (VEs). O projeto foi desenvolvido como parte das entregas acadêmicas (Sprint 1) do curso de Ciência da Computação da FIAP.

---

##  Integrantes da Equipe

| Nome | RM |
| :--- | :--- |
| **Julia Johanson Peniche Dias Da Silva** | 572220 |
| **Lucas Bomfim Leite** | 570420 |
| **Eduardo Barcelos De Carvalho Braziliano**| 573274 |

---

## Descrição da Solução

O **ChargeGrid Intelligence** é uma simulação em Python de um ecossistema de recarga de veículos elétricos integrado a fontes de energia renovável (solar) e à rede elétrica de um edifício comercial. O objetivo principal da solução é **evitar a sobrecarga da infraestrutura elétrica** ao mesmo tempo em que otimiza a distribuição de energia para os veículos conectados.

O sistema atua monitorando em tempo real o consumo predial e a geração de energia solar. Com base nesses dados voláteis, ele aplica um algoritmo de balanceamento dinâmico (*Dynamic Load Balancing*) que ajusta a potência liberada para os carregadores, garantindo segurança e eficiência energética, além de calcular os custos de recarga com base em tarifas dinâmicas (horários de pico).

---

##  Arquitetura e Fluxo do Sistema

A arquitetura lógica do script foi dividida nas seguintes etapas principais:

1.  **Gestão de Identidade e Acesso:**
    * O usuário é autenticado via documento e recebe um ID único de sessão para controle de consumo.
2.  **Monitoramento Ambiental (Simulação):**
    * O sistema lê (simula) a geração de energia solar excedente e a carga atual de consumo do prédio em quilowatts (kW).
3.  **Balanceamento Dinâmico de Carga (Core Logic):**
    * Calcula a energia total disponível: `(Capacidade Máxima do Prédio - Consumo Atual) + Geração Solar`.
    * Se o consumo predial exceder o limite de segurança, a recarga é pausada.
    * Caso haja energia, ela é dividida de forma igualitária entre os VEs conectados, respeitando o limite físico do carregador (ex: 22 kW).
4.  **Tarifação Inteligente:**
    * Aplica uma taxa variável (R$/kWh) dependendo do estresse da rede (horário de pico vs. fora de pico).
5.  **Faturamento (Mock OCPP API):**
    * Gera um extrato final detalhando a energia consumida e o valor financeiro da sessão de recarga.

---

##  Instruções Básicas de Uso

### Pré-requisitos
* **Python 3.x** instalado na máquina. Nenhuma biblioteca externa (`pip install`) é necessária, pois o projeto utiliza apenas bibliotecas nativas (`time`, `random`).

### Como Executar
1.  Clone este repositório para a sua máquina local:
    ```bash
    git clone [https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git](https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git)
    ```
2.  Navegue até a pasta do projeto:
    ```bash
    cd SEU_REPOSITORIO
    ```
3.  Execute o script via terminal:
    ```bash
    python nome_do_arquivo.py
    ```
    *(Nota: substitua `nome_do_arquivo.py` pelo nome exato do arquivo Python salvo, por exemplo, `main.py` ou `chargegrid.py`)*

4. Acompanhe no terminal o log de execução, que simulará ciclos de leitura da rede elétrica e exibirá o faturamento final.

---

##  Materiais Técnicos Relevantes

O desenvolvimento desta PoC foi fundamentado nos seguintes conceitos técnicos:

* **Dynamic Load Balancing (DLB):** Algoritmo crucial para infraestruturas de recarga, permitindo que múltiplos carregadores operem simultaneamente sem desarmar os disjuntores da instalação matriz.
* **Integração V2G / Smart Grid (Conceitual):** Preparação lógica para redes elétricas inteligentes que conversam com fontes de geração distribuída (painéis solares).
* **Protocolo OCPP (Open Charge Point Protocol):** A saída final do sistema simula as transações de faturamento padrão enviadas por APIs OCPP utilizadas mundialmente por estações de recarga.
* **Linguagem & Bibliotecas:** Desenvolvido em Python puro utilizando Programação Orientada a Objetos (POO).

---
*Desenvolvido com dedicação pela equipe de Engenharia de Software / Ciência da Computação.*

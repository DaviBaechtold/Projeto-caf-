
# Projeto: Cafeteria Automática (freelance)

> Repositório contendo esquemáticos, arquivos de PCB, documentação e fotos do protótipo de uma cafeteira automática desenvolvida como trabalho freelance para uma startup.

Resumo
- Cliente: startup que deseja montar uma cafeteria com uma cafeteira automática.
- Objetivo: projeto eletrônico e mecânico para controlar vários modos e tipos de café usando múltiplos motores e atuadores.
- Escopo do repositório: esquemáticos (JSON), projetos de PCB (JSON/PDF/PNG), documentação e fotos da montagem.

Contexto do projeto
- A cafeteira foi projetada para operar em modos configuráveis (ex.: expresso, lungo, americano, cappuccino) e suportar diferentes perfis de moagem, dosagem e fluxo.
- Vários motores/atuadores controlam componentes como bomba, moinho, agitador, posicionamento de porta-filtro, válvulas e dosadores.
- Este repositório contém os arquivos gerados durante o desenvolvimento (esquemáticos, versões de PCB, desenhos e fotos). Alguns arquivos têm nomes gerados automaticamente pela ferramenta CAD/EDA — recomenda-se padronizar quando for mover para repositórios de produção.

Estrutura proposta do repositório

- `schematics/` — arquivos do esquemático (JSON exportado da ferramenta), imagens de visão geral do diagrama.
- `pcb/` — arquivos de projeto de PCB (JSON), imagens e PDFs das camadas e renderizações (`pcb_front.png`, `pcb_front.pdf`, `pcb_back.pdf`, etc.).
- `docs/` — documentação adicional e PDFs completos (ex.: `PCB_all_layers.pdf`, notas de projeto, `README_original.txt`).
- `photos/` — fotos do protótipo, montagem e testes (nomes podem ser padronizados por data/ordem).

Como visualizar e usar os arquivos

- Esquemáticos (`*.json`) — abra na mesma ferramenta CAD/EDA que foi usada para exportar (ex.: KiCad, EasyEDA, Altium, etc.).
- Arquivos de PCB (`*.pdf`, `*.png`) — para revisão e impressão de máscaras/gerbers.
- Fotos — revisão visual das construções e pontos de atenção na montagem.

Checklist de revisão (antes de enviar para fábrica / cliente)

1. Gerar Gerbers e arquivos de fabricação e checar em visualizador de Gerber.
2. Preparar BOM com referências, fabricantes e tolerâncias.
3. Validar footprint e netlist nos esquemáticos vs PCB (DRC/ERC).
4. Testes de bancada do protótipo: alimentação, sensores, segurança e intertravamentos mecânicos.


Data de atualização: 2025-09-15

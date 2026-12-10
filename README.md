# Landing page – Gestão pública completa (white label)

Página de apresentação da plataforma (gestão pública e da saúde, com ERP e CRM para o comércio local). Os números vêm do **Termo de Referência – Anexo I** (10.008 requisitos, 135 módulos, 378 páginas, incluindo 1.471 de ERP e CRM).

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | Landing page completa, autocontida (HTML + CSS + JS, sem build). Abra direto no navegador. |
| `capa-linkedin.png` | Capa do LinkedIn em 1584×396 px, no mesmo estilo da página. |
| `capa-linkedin.html` | Fonte da capa (edite o texto e gere o PNG de novo). |
| `docs/Termo_de_Referencia_Anexo_I_Gestao_Publica_Saude_ERP_CRM.docx` | Termo de Referência ampliado (saúde + ERP e CRM) que originou os números. |

## Seções da página

1. Hero com painel do sistema animado (fila Manchester, mapa de leitos, atendimentos por hora).
2. Números: 10.008 requisitos, 135 módulos, 378 páginas, 22 integrações.
3. Plataforma: Gestão pública, Saúde, ERP para o comércio e CRM.
3. **Estúdio white label**: troque paleta, cor e nome e a página inteira muda ao vivo.
4. **Gestão completa**: rosca por área, busca e ranking dos 110 módulos, distribuição por tipo de requisito.
5. Jornada do paciente (recepção → faturamento SUS), integrações SUS/ICP-Brasil/LGPD, critérios da POC, CTA e rodapé.

## Como trocar a marca padrão

No `index.html`, procure `const P=[` (paletas) e o valor padrão do campo `nm` (`Thotia`). Cada módulo soma um sufixo ao nome pelo atributo `data-suf` (Gestão, Saúde, ERP, CRM, Comércio). A cor principal fica em `--b` e a de apoio em `--b2` no início do CSS.

## Gerar a capa de novo

```bash
google-chrome --headless=new --hide-scrollbars --window-size=1584,396 --screenshot=capa-linkedin.png capa-linkedin.html
```

Os dados do painel do hero são ilustrativos; os números de requisitos vêm do resumo quantitativo do Termo de Referência.

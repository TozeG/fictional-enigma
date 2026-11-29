# 3. Plano de Implementação

## 3.1 Roteiro por versões

| Versão | Duração indicativa | Entregáveis | Critério de aceitação (verificável) |
|---|---|---|---|
| **v0.1: Fundação** *(feito neste repositório)* | — | Norma PT-AO, protocolo de achados, 9 agentes, comando `/revisao-editorial`, validador, kit de calibração | `editorial.py` rejeita os 3 achados defeituosos do exemplo ✔ |
| **v0.2: Calibração** *(concluída, 28 de Novembro de 2026)* | — | 3 execuções, instruções ajustadas. Ver `calibracao/registo-calibracao.md` | 16/16 e 0 armadilhas nas 3 execuções ✔; duplicação de 48 % → 8,3 % |
| **v0.3: Piloto real** *(concluído, 29 de Novembro de 2026: obra completa revista, provas APTO, 34 fontes verificadas na web)* | — | Livro de ≈ 37 000 palavras: macro na obra completa, micro em 6400 palavras. 95 achados, 86 validados; rejeição por mérito 4,2 %; 0 excertos não literais; 11 versões com diferenças verificadas; **aceitação pelo autor 85 % (53/62)** | Critério ≥ 70 % ✔. *Ressalva:* o autor escolheu quase sempre a opção recomendada, por isso a taxa pode medir confiança na recomendação e não acordo independente; na v1.0 é obrigatório um revisor humano em paralelo |
| *(critério original v0.3)* | Semanas 2 e 3 | Um capítulo ou artigo real (5000 a 10 000 palavras) com revisão humana paralela | Taxa de aceitação dos achados pelo autor ≥ 70 %; rejeição pelo auditor < 15 %; nenhum angolanismo alterado indevidamente |
| **v0.4: Integrações** | Semana 4 | LanguageTool `pt-AO` (servidor local), Pandoc `.docx`, Crossref | Pipeline `.docx → revisão → .docx` sem perda de estilos; DOI validados automaticamente |
| **v1.0: Operação** | Mês 2 | Primeira obra completa; folha de estilo madura; métricas por obra | Revisor de provas dá APTO; registo de alterações a 100 %; tempo e custo medidos |
| **v1.x: Especialização** | Contínuo | Perfis por género (académico, literário, institucional, jornalístico); calibração alargada (50 ou mais erros por género) | Métricas por género estáveis ou a melhorar |
| **v2.0: Escala** | Quando houver volume | Agent SDK/API, fila de obras, painel de métricas, segunda opinião de outro modelo | Definir quando o volume o justificar |

## 3.2 Primeiros passos práticos (hoje)

1. Abrir este repositório no Claude Code.
2. Testar o validador:
   ```bash
   python3 ferramentas/editorial.py validar calibracao/texto-teste.md calibracao/exemplo-achados.json
   ```
3. Correr a calibração: `/revisao-editorial calibracao/texto-teste.md` (responder «avance» ao brief). Depois avaliar o resultado:
   ```bash
   python3 ferramentas/editorial.py avaliar projectos/<obra>/achados/consolidado.json calibracao/gabarito.json
   ```
4. Ajustar as instruções do agente que falhar e repetir até cumprir o critério da v0.2.

## 3.3 Métricas de qualidade

| Métrica | Fórmula | Meta |
|---|---|---|
| Cobertura (recall) | erros semeados detectados ÷ total semeado | ≥ 80 % (v0.2), ≥ 90 % (v1.x) |
| Falsos positivos críticos | armadilhas "corrigidas" | 0 |
| Precisão percebida | achados aceites pelo autor ÷ achados apresentados | ≥ 70 % |
| Rejeição pelo auditor | rejeitados ÷ propostos, por agente | < 15 % |
| Rastreabilidade | alterações com id de achado ÷ alterações totais | 100 % |

## 3.3-A Lições operacionais do piloto (28–29 de Novembro de 2026)

- **Limite de utilização:** um livro de cerca de 37 000 palavras revisto numa só sessão esgotou duas vezes o limite de 5 horas da conta. Para obras longas, a revisão divide-se por sessões (uma ou duas partes de cada vez), cada agente grava os achados à medida que trabalha e os agentes interrompidos são retomados, em vez de relançados.
- **Substituições globais:** todas as substituições em lote verificam o contexto antes de aplicar. Num caso, a renomeação C0–C5 → N0–N5 corrompeu 5 códigos de um URL (`%C3`), e o erro só foi detectado na revisão seguinte. Há três regras:
  - os padrões excluem URLs e referências;
  - cada lote conta as ocorrências por contexto antes de as aplicar;
  - as alterações de formatação (itálico) comparam a formatação carácter a carácter antes e depois.
- **Decisões já tomadas:** os agentes recebem um `CONTEXTO.md` com as decisões do autor, e o auditor rejeita os achados que as reabram.
- **Renomeações em toda a obra:** a procura e a verificação final fazem-se **sem distinguir maiúsculas de minúsculas** e sobre **todas as partes do `.docx`** (texto, títulos de caixa, cabeçalhos, notas, atributos). Na troca «Mulemba» → «Etu», 19 títulos em maiúsculas escaparam à v22 e só foram apanhados na conferência seguinte. A revisão de provas de trechos alterados não substitui esta procura global.
- **Verificação de fontes na web (29 de Novembro de 2026):** feita com autorização do autor, só com consultas genéricas e sem texto do livro. Dos 34 pontos, 9 eram divergentes. Entre eles estavam uma síntese invertida (Kim et al., 2004), outra que não correspondia ao estudo (Gu et al., 2024), um regulamento entretanto alterado (UE 2026/1744) e o nome fictício «Mulemba», coincidente com uma resseguradora real criada em 2026. **As afirmações que o verificador marcou como vindas da memória (M) acertaram nas 8 que se puderam confirmar (a 9.ª, o NPS, não foi pesquisada).** Confirma-se a regra: o que vem da memória do modelo fica como `consulta-autor` até haver fonte.

## 3.4 Matriz de riscos

| Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|
| Regras ou fontes inventadas pelo modelo | Média | Alto | Fonte obrigatória para `obrigatoria`; auditor; proibição explícita |
| "Europeização" ou "brasileirização" de angolanismos | Média | Alto | Tripla classificação; armadilhas na calibração; auditor focado |
| Perda da voz do autor | Média | Alto | Perfil de voz no estilista; reescritas só como `consulta-autor`; G2 |
| Grafia AO90 introduzida por hábito do modelo | Alta | Médio | Tabela de contrastes na norma; LanguageTool `pt-AO`; gabarito |
| Fuga de manuscrito confidencial | Baixa | Alto | Autorização no brief; LanguageTool local; sem serviços externos por defeito |
| Custo elevado em obras longas | Média | Médio | Sonnet e Haiku nas tarefas volumosas; Opus só onde o erro custa mais |
| Mudança de estatuto do AO90 em Angola | Baixa | Médio | Reconfirmar anualmente; a norma de projecto já é parametrizável no brief |
| Dependência de uma só plataforma | Baixa | Médio | Agentes em Markdown simples, portáveis para qualquer API |

## 3.5 Responsabilidades (RACI simplificada)

| Actividade | Autor | Editor humano | Editor-chefe (IA) | Especialistas (IA) | Auditor (IA) |
|---|---|---|---|---|---|
| Brief | A | R | C | — | — |
| Decisões estruturais (G1) | **A** | C | R | C | — |
| Produção de achados | — | I | A | **R** | — |
| Validação de achados | — | C | A | — | **R** |
| Aceitação (G2) | **A** | R | C | — | I |
| Aprovação final para publicação | **A** | **R** | C | — | C |

R = executa · A = decide e responde · C = consultado · I = informado

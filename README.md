Guia de Estudos: Segurança em CI/CD e Supply Chain
Contexto: Este projeto foi desenvolvido como parte do desafio da DIO, focado em utilizar o NotebookLM para consolidar conhecimentos sobre a proteção de artefatos e automação de segurança.

🎯 Objetivos
Compreender os riscos do OWASP Top 10 para CI/CD.

Explorar o framework SLSA para garantir a integridade de builds.

Documentar o uso de IA como ferramenta de apoio na análise de vulnerabilidades em pipelines.

📚 Curadoria de Fontes
[OWASP Top 10 CI/CD Security Risks]: Documento base para entender vetores de ataque em automação.

[SLSA (Supply-chain Levels for Software Artifacts)]: Framework de segurança para integridade de artefatos.

[Documentação JFrog Xray]: Focada em análise de composição de software (SCA) e conformidade.

Técnica,Prompt Testado,Resultado/Cicatriz (Troubleshooting)
Zero-shot,"""Quais os riscos de usar imagens Docker públicas?""","Resposta correta, mas muito genérica. Não citou riscos específicos de poisoning."
Role Prompting,"""Aja como um Purple Team Analyst. Analise a fonte [OWASP] e liste os 3 riscos mais críticos para quem usa GitHub Actions.""",Melhorou muito. A IA focou em Poisoned Pipeline Execution e Secret Leakage.
Few-shot,"""Formate a análise de vulnerabilidades assim: [CVE] - [Severidade] - [Mitigação]. Exemplo: CVE-2024...","A IA seguiu o padrão perfeitamente, ideal para gerar relatórios de SOC."
O Gemini disse
Com certeza! Vamos estruturar esse projeto para que ele não seja apenas uma entrega acadêmica, mas um portfólio de alto nível que demonstre sua transição para Cybersecurity.

Como você já domina DevOps (Kubernetes, JFrog, GitHub Actions), o tema ideal para unir seus mundos é: "Segurança na Cadeia de Suprimentos de Software e Defesa de Pipelines CI/CD".

Aqui está o roteiro passo a passo para você montar o seu repositório "Nota 10":

1. Estrutura do Repositório no GitHub
Nome sugerido: cyber-supply-chain-notebooklm

Arquivos essenciais:

README.md (O documento principal)

/fontes (Pasta com os PDFs ou links das fontes utilizadas)

/prompts (Arquivo .txt ou .md com o histórico dos testes)

2. Conteúdo do README.md (O Template)
Abaixo, preparei um esboço que você pode copiar e adaptar:

🛡️ Guia de Estudos: Segurança em CI/CD e Supply Chain
Contexto: Este projeto foi desenvolvido como parte do desafio da DIO, focado em utilizar o NotebookLM para consolidar conhecimentos sobre a proteção de artefatos e automação de segurança.

🎯 Objetivos
Compreender os riscos do OWASP Top 10 para CI/CD.

Explorar o framework SLSA para garantir a integridade de builds.

Documentar o uso de IA como ferramenta de apoio na análise de vulnerabilidades em pipelines.

📚 Curadoria de Fontes
[OWASP Top 10 CI/CD Security Risks]: Documento base para entender vetores de ataque em automação.

[SLSA (Supply-chain Levels for Software Artifacts)]: Framework de segurança para integridade de artefatos.

[Documentação JFrog Xray]: Focada em análise de composição de software (SCA) e conformidade.

🧠 Engenharia de Prompts e "Cicatrizes"
Nesta seção, você deve mostrar como "moldou" a IA.

Técnica	Prompt Testado	Resultado/Cicatriz (Troubleshooting)
Zero-shot	"Quais os riscos de usar imagens Docker públicas?"	Resposta correta, mas muito genérica. Não citou riscos específicos de poisoning.
Role Prompting	"Aja como um Purple Team Analyst. Analise a fonte [OWASP] e liste os 3 riscos mais críticos para quem usa GitHub Actions."	Melhorou muito. A IA focou em Poisoned Pipeline Execution e Secret Leakage.
Few-shot	"Formate a análise de vulnerabilidades assim: [CVE] - [Severidade] - [Mitigação]. Exemplo: CVE-2024...	A IA seguiu o padrão perfeitamente, ideal para gerar relatórios de SOC.
Dificuldade encontrada: A IA inicialmente alucinou sobre uma flag específica do Helm. Solução: Forcei o contexto para usar apenas a fonte carregada no NotebookLM, eliminando o erro.

📖 Miniguia de Estudo (Entrega Final)
Resumo Estruturado
A segurança da cadeia de suprimentos não é apenas sobre o código, mas sobre quem o constrói e onde ele é armazenado. O uso de ferramentas como Xray integradas ao JFrog permite que o scan de vulnerabilidades seja parte do "Shift Left", detectando problemas antes do deploy em Kubernetes.

📝 Glossário
SBOM (Software Bill of Materials): A "lista de ingredientes" do seu software.

Drift de Configuração: Quando o ambiente de produção diverge da infraestrutura como código (IaC).

Poisoned Pipeline Execution (PPE): Ataque onde o invasor injeta código malicioso diretamente no fluxo de build.

🤖 Prompts Reutilizáveis para Revisão
"Com base no resumo do SLSA, quais requisitos nível 3 ainda não estamos cumprindo neste pipeline?"

"Explique a diferença entre SCA e SAST para um desenvolvedor iniciante."

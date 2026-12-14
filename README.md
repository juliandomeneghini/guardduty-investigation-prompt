# 🧩 Meus Desafios Criativos — DIO

Repositório dedicado ao registro, versionamento e documentação dos **Desafios Criativos** desenvolvidos durante as trilhas de estudo em **Segurança da Informação, Cloud (AWS) e Engenharia de Prompts** na [Digital Innovation One (DIO)](https://www.dio.me/).

---

## 📂 Desafios Publicados

| Desafio | Tema / Foco Técnico | Arquivo |
| :--- | :--- | :--- |
| **Do Alerta à Resposta: Prompt para Investigar um Achado do Amazon GuardDuty** | Triagem de incidentes na AWS, engenharia de prompts estruturada, separação entre evidências e hipóteses, prevenção de alucinações e contenção reversível/irreversível. | [`prompt-guardduty.md`](./prompt-guardduty.md) |

---

## 🎯 Destaque: Investigação de Achados no Amazon GuardDuty

O arquivo [`prompt-guardduty.md`](./prompt-guardduty.md) contém um prompt estruturado para apoiar analistas de infraestrutura e segurança na triagem inicial de alertas do **Amazon GuardDuty** (como `UnauthorizedAccess:EC2/SSHBruteForce`).

### O que o prompt garante:
* **Contexto explícito:** define recurso afetado, severidade, janela de tempo e perfil técnico de quem vai ler a análise.
* **Estrutura padronizada de resposta:**
  1. Tradução do alerta em linguagem simples;
  2. Hipóteses ordenadas por probabilidade;
  3. Evidências que confirmam ou descartam cada hipótese (indicando logs e serviços exatos como CloudTrail, VPC Flow Logs e `/var/log/auth.log`);
  4. Ações de contenção separadas entre reversíveis e irreversíveis (com análise de impacto);
  5. Pendências necessárias para encerramento do caso.
* **Guardrails anti-alucinação:** proíbe inventar IDs de instância, IPs, regiões ou regras de Security Group, exigindo que a IA pergunte antes de concluir quando faltarem dados.

---

## 👤 Autor

**Julian Domeneghini**  
GitHub: [@juliandomeneghini](https://github.com/juliandomeneghini) 
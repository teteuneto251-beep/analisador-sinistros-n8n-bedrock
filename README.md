# analisador-sinistros-n8n-bedrock
Descrição do Repositório Automação de análise de documentos de sinistro com Amazon Bedrock como núcleo de IA e N8N para comunicação inteligente. O projeto integra Sate + AWS Serverless (S3, API Gateway, Lambda, Textract, DynamoDB, SES) para processar PDFs de sinistro, gerar relatórios e responder automaticamente clientes via e-mail e WhatsApp. 

📄 Analisador de Sinistros — Fase 2 (N8N + AWS Bedrock)

🏢 DocSmart Seguros

Transformando documentos em decisões.

🎯 Missão

Automatizar e tornar inteligente a análise de documentos de sinistro utilizando Inteligência Artificial e Tecnologia em Nuvem, reduzindo o tempo de processamento, aumentando a precisão das informações e gerando mais valor para seguradoras e seus clientes.

Valores

- 🚀 AUTOMAÇÃO → Processos mais rápidos e eficientes
- 🧠 INTELIGÊNCIA → IA que entende e extrai o que realmente importa
- 🔒 CONFIANÇA → Informações seguras para decisões confiáveis
- ☁️ INOVAÇÃO → Soluções modernas e escaláveis na nuvem

---

📌 Objetivo Técnico

Automatizar o fluxo de comunicação com clientes e análise de documentos de sinistro:

- Receber e-mails e mensagens via N8N
- Processar documentos utilizando Site Web + AWS Serverless
- Utilizar Amazon Bedrock (Nova Pro) para interpretação inteligente
- Armazenar resultados no Amazon DynamoDB
- Enviar relatórios automáticos por Amazon SES e WhatsApp (Twilio API)

---

🏗️ Arquitetura Simplificada

Cliente
   │
   ▼
N8N (Email / WhatsApp)
   │
   ▼
Site Web
   │
   ▼
Amazon S3
   │
   ▼
API Gateway
   │
   ▼
AWS Lambda Agent
   │
   ├── Amazon Textract
   │
   └── Amazon Bedrock (Nova Pro)
           │
           ▼
Amazon DynamoDB
           │
           ▼
N8N
   │
   ├── Amazon SES (Email)
   └── Twilio WhatsApp API

---

🔧 Serviços Utilizados

Serviço| Função
Amazon S3| Armazenamento dos PDFs
Amazon Textract| OCR e extração de texto
Amazon Bedrock| IA para análise dos documentos
AWS Lambda| Execução do agente de processamento
Amazon DynamoDB| Armazenamento dos resultados
Amazon API Gateway| Endpoint REST para integração
Amazon SES| Envio de e-mails
Twilio WhatsApp API| Envio de mensagens
Amazon CloudWatch| Logs e monitoramento
N8N| Automação dos fluxos

---

🚀 Instalação do N8N

Opção 1 — AWS Cloud (EC2)

docker run -it --rm \
-p 5678:5678 \
n8nio/n8n

Opção 2 — Ambiente Local

npm install n8n -g
n8n start

---

✅ Fluxo de Teste

1. Cliente envia e-mail contendo PDF de sinistro.
2. N8N captura o anexo automaticamente.
3. Documento é enviado para o Site Web.
4. Site Web envia o arquivo para o Amazon S3.
5. API Gateway aciona a AWS Lambda.
6. Lambda utiliza Amazon Textract para extrair o texto.
7. Amazon Bedrock analisa as informações.
8. Resultado é armazenado no Amazon DynamoDB.
9. N8N consulta os dados processados.
10. Relatório é enviado por e-mail e WhatsApp.

---

📂 Estrutura do Projeto

analisar-sinistros-n8n-bedrock/
│
├── lambda/
│   └── lambda_function.py
│
├── docs/
│   └── arquitetura.png
│
├── n8n/
│   └── workflow.json
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── app.js
│
└── README.md

---

🔐 Segurança

- Controle de acesso via IAM
- Criptografia dos arquivos no Amazon S3
- Logs centralizados no CloudWatch
- Comunicação segura via HTTPS
- Políticas de menor privilégio (Least Privilege)

---

📈 Benefícios da Solução

- Redução do tempo de análise
- Menor intervenção manual
- Escalabilidade automática
- Integração com múltiplos canais
- Maior precisão na extração de dados
- Melhor experiência para o cliente

---

👥 Equipe

Projeto desenvolvido durante a Fase 2 do Hackathon EDN & AWS 2026.

Tecnologias Principais

- 🤖 Núcleo de IA: Amazon Bedrock
- 📲 Comunicação: N8N
- ☁️ Infraestrutura: AWS Serverless
- 📄 OCR: Amazon Textract
- 📧 Notificações: Amazon SES
- 💬 Mensageria: Twilio WhatsApp API

---

🏆 DocSmart Seguros

Transformando documentos em decisões.

imagens 
<img width="474" height="206" alt="th" src="https://github.com/user-attachments/assets/758b3afc-c372-4a4c-964d-b069643ff3dd" />
<img width="474" height="277" alt="th (1)" src="https://github.com/user-attachments/assets/cdd56ada-e5c3-4d98-889f-456a6e50b793" />

<img width="1536" height="1024" alt="Copilot_20260619_072558" src="https://github.com/user-attachments/assets/e90cc8a5-1de7-490b-8fe9-c56dc6810066" />
<img width="1536" height="1024" alt="Copilot_20260619_072550" src="https://github.com/user-attachments/assets/67a60c9c-e3ff-4fd6-b706-c669bc66dbe5" />
<img width="1536" height="1024" alt="Copilot_20260619_072648" src="https://github.com/user-attachments/assets/6bffbe4b-241e-4d91-99de-c2bc4f70f06d" />


# 📌 Processo Seletivo Automatizado com n8n

## 📖 Descrição

Projeto desenvolvido em **n8n** que automatiza um processo seletivo. O workflow lê dados de candidatos a partir de uma planilha (Excel/Google Sheets), avalia cada candidato conforme critérios pré-definidos e realiza comunicações automáticas por e-mail.

Candidatos aprovados recebem uma mensagem individual de aprovação, enquanto é gerada e enviada uma lista consolidada com os candidatos reprovados.

---


## 🧩 Workflow Overview

![Workflow Overview](docs/workflow.jpg)

---

## ⚙️ Funcionalidades

* ⏰ Disparo automático por data e hora configuradas
* 📄 Leitura de dados de candidatos a partir de planilha
* ✅ Validação automática de requisitos (experiência e escolaridade)
* 📧 Envio de e-mail de aprovação para candidatos aprovados
* 📋 Geração de lista de candidatos reprovados
* 📨 Envio de e-mail com a lista de reprovados para o RH
* ⏳ Controle de envio com intervalo entre e-mails

---

## 🧠 Critérios de Avaliação

Um candidato é considerado **aprovado** quando atende simultaneamente aos seguintes requisitos:

* Mais de **5 anos de experiência**
* **Grau de escolaridade** igual a *Superior*

Caso contrário, o candidato é classificado como **reprovado**.

---

## 🔗 Estrutura do Workflow

1. **Schedule Trigger** – Dispara o fluxo na data e hora configuradas
2. **Google Sheets** – Obtém os dados dos candidatos
3. **IF (Candidato Aprovado?)** – Valida os critérios definidos
4. **Split In Batches** – Processa os candidatos aprovados individualmente
5. **Email Send** – Envia e-mail de aprovação
6. **Wait** – Aguarda 5 segundos entre envios
7. **Aggregate** – Gera um array com os nomes dos candidatos reprovados
8. **Email Send** – Envia a lista de candidatos reprovados ao RH

---

## 🛠️ Tecnologias Utilizadas

* [n8n](https://n8n.io/)
* Google Sheets
* SMTP (envio de e-mails)

---

## 🚀 Como Utilizar

1. Importe o arquivo do workflow (`.json`) no n8n
2. Configure as credenciais:

   * Google Sheets
   * SMTP (e-mail)
3. Ajuste os critérios de aprovação conforme necessário
4. Ative o workflow

---

## 📌 Observações

* Os nomes das colunas da planilha devem corresponder aos utilizados no workflow.
* O projeto pode ser facilmente adaptado para outros critérios ou formatos de entrada.

---

## 👩‍💻 Autora
Feito com ❤️ por [Jezebel Guedes](https://www.linkedin.com/in/jezebel-guedes/) 👋Vamos nos conectar!



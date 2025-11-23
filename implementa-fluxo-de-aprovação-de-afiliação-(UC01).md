# Rede Mais Social – Guia Visual e Fluxo de Uso

> 💡 **Referência principal:** Especificação de Requisitos de Software – UC002 Solicita Afiliação (versão 1.0).  
> Cada seção abaixo menciona explicitamente o passo do fluxo principal ou regras RN1–RN5.

---

## 1. Landing page / Porta de entrada

![Landing Page](https://raw.githubusercontent.com/Rdtcm/ONG-Project/main/docs/images/home.png)

- **URL:** `/`
- **Objetivo:** apresenta a Rede Mais Social e contém os botões “Solicitar Afiliação” e “Cadastro”, alinhados à seção “Objetivo do Documento”.
- **Ligação com a especificação:** inicia o fluxo do UC002 (Passo 1) ao encaminhar o usuário para seleção PF/PJ a partir do botão “Solicitar Afiliação”.

---

## 2. Seleção PF x PJ

<img alt="selecionar-tipo" src="https://github.com/user-attachments/assets/16f3d387-8703-4dd3-a53a-97190e50e232" style="max-width: 800px; height: auto;"/>


- **URL:** `/afiliacao/inicio`
- **Descrição:** modal pergunta se o solicitante é Pessoa Física ou Pessoa Jurídica antes de preencher e-mail + CPF/CNPJ.
- **Especificação:** corresponde ao **Passo 1 (Ações do Ator)** e prepara o sistema para o **Passo 2 (verificar duplicidade)**.

---

## 3. Identificação – Pessoa Física

![Identificação PF](https://raw.githubusercontent.com/Rdtcm/ONG-Project/main/docs/images/identificacao-pf.png)
<img alt="identificacao-pf" src="https://github.com/user-attachments/assets/8a0ba259-428d-4a6d-9ab4-b18c44e2fb45" style="max-width: 800px; height: auto;"/>

- **URL:** `/afiliacao/iniciar` (após seleção PF)
- **Campos:** Nome, CPF (readonly), sexo, data de nascimento, nacionalidade, endereço residencial, profissão.
- **Especificação:** cobre o **Passo 3** (“Sistema exibe formulário de identificação”) e aplica RN3 (checagem de dados pessoais).

---

## 4. Identificação – Pessoa Jurídica

![Identificação PJ](https://raw.githubusercontent.com/Rdtcm/ONG-Project/main/docs/images/identificacao-pj.png)
<img alt="identificacao-pj" src="https://github.com/user-attachments/assets/7f772108-4556-4152-9982-94b9dfbfcc1a" style="max-width: 800px; height: auto;"/>

- **URL:** `/afiliacao/iniciar` (após seleção PJ)
- **Campos:** CNPJ, razão social, endereço comercial e representante legal.
- **Especificação:** ancora o **Passo 3** para CNPJ e prepara o **Fluxo alternativo – Passo 5 (Candidato é CNPJ)**.

---

## 5. Certidões Obrigatórias (PJ)

![Certidões](https://raw.githubusercontent.com/Rdtcm/ONG-Project/main/docs/images/certidoes.png)
<img alt="certidoes" src="https://github.com/user-attachments/assets/5854c310-926c-4a13-bdcc-51e9f6ac40a3" style="max-width: 800px; height: auto;"/>

- **URL:** `/afiliacao/certidoes`
- **Função:** permite adicionar múltiplas certidões (tipo, número, emissão, validade, arquivo). Há botão “+ Adicionar certidão”.
- **Especificação:** cumpre RN4/RN5 e o fluxo alternativo que exige upload de certidões antes de prosseguir.

---

## 6. Perfil, Habilidades e Interesses

![Perfil](https://raw.githubusercontent.com/Rdtcm/ONG-Project/main/docs/images/perfil.png)
<img alt="perfil" src="https://github.com/user-attachments/assets/bc8f1cfa-44c6-43cc-8121-0e19142757f7" style="max-width: 800px; height: auto;"/>

- **URL:** `/afiliacao/identificacao` (etapa “perfil”)
- **Campos:** habilidades, interesses (ambos separados por vírgula) e tipo de perfil (mentor, voluntário, parceiro).
- **Especificação:** Passos 6–8 (“Sistema exibe formulário de Perfil; valida e armazena”).

---

## 7. Termo de Compromisso
<img alt="termo" src="https://github.com/user-attachments/assets/dfabaaba-5c48-4a55-8cf4-135d557d2233" style="max-width: 800px; height: auto;"/>



- **URL:** `/afiliacao/perfil` (submissão direciona para termo)
- **Ações:** aceitar ou rejeitar o termo vigente (v.1.0).
- **Especificação:** Passos 9–11 (armazenar aceite e mudar situação para “Aguardando Validação”).  
  Caso rejeite, a aplicação segue o fluxo alternativo que encerra o processo.

---

## 8. Validação de E-mail

![Validação de E-mail](https://raw.githubusercontent.com/Rdtcm/ONG-Project/main/docs/images/validar-email.png)
<img alt="validar-email" src="https://github.com/user-attachments/assets/ae19e8dc-b7a8-4816-ab03-a213f06b1dfd" style="max-width: 800px; height: auto;"/>

- **URL:** `/afiliacao/termo`
- **Conteúdo:** token temporário (gerado por `EmailValidacao`) e campo para colar o código recebido.
- **Especificação:** cumpre RN1/RN2 e os **Passos 12–16** (enviar link, validar token, atualizar status para “Aguardando aprovação”).

---

## 9. Aguardando aprovar

![Landing Page](https://raw.githubusercontent.com/Rdtcm/ONG-Project/main/docs/images/aguardando-aprovacao.png)
<img alt="aguardando-aprovacao" src="https://github.com/user-attachments/assets/1b8806db-a598-4ba3-a1be-2e0ff2cd913c" style="max-width: 800px; height: auto;"/>

---

## 10. Login

![Login](https://raw.githubusercontent.com/Rdtcm/ONG-Project/main/docs/images/login.png)

- **URL:** `/login`
- **Fluxo:** autentica o usuário usando credenciais criadas anteriormente. Mensagens de sucesso/erro aparecem conforme `IndexController`.
- **Especificação:** embora não detalhado no UC002 original, esse passo reforça RN1 (só acessa quem validou e criou senha).

---

## 11. Cadastro de Senha

![Cadastro de Senha](https://raw.githubusercontent.com/Rdtcm/ONG-Project/main/docs/images/cadastro-senha.png)

- **URL:** `/cadastro-senha`
- **Função:** cria/atualiza credenciais. Após sucesso, redireciona para `/login`.
- **Especificação:** suporte operacional para RN1 (conta só liberada após cadastro + validação de e-mail).

---

## 12. Modal “Esqueci a senha”

![Cadastro de Senha](https://raw.githubusercontent.com/Rdtcm/ONG-Project/main/docs/images/recuperar-senha.png)

- **Contexto:** modal dentro de `/login`.
- **Descrição:** permite simular o envio de link de redefinição (comportamento aderente ao requisito não funcional de usabilidade).

---

## 13. Fluxo Resumido

1. **Landing (`/`)** → Solicitar Afiliação.  
2. **Seleção PF/PJ (`/afiliacao/inicio`)** → Verifica duplicidade.  
3. **Identificação** (PF ou PJ) →  
   - PF segue direto para Perfil.  
   - PJ vai para Certidões antes do Perfil.  
4. **Perfil** → Termo → Envio de Token.  
5. **Aceite**  
   - Se aceitar: status `AGUARDANDO_VALIDACAO`, envia token e solicita validação.  
   - Se rejeitar: processo encerrado.  
6. **Validação de e-mail** → status `AGUARDANDO_APROVACAO`.  
7. **Login / Cadastro de senha** controlam quem pode iniciar o fluxo novamente.

---

## Tabelas do banco de dados Rede + Social

```markdown
ryan@Debian:~$ mysql -u root -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 80
Server version: 8.0.44 MySQL Community Server - GPL

Copyright (c) 2000, 2025, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> use rede_mais_social;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> show tables;
+----------------------------+
| Tables_in_rede_mais_social |
+----------------------------+
| afiliacao                  |
| afiliacoes                 |
| candidato                  |
| candidatos                 |
| certidao                   |
| certidoes                  |
| conta_acesso               |
| email_validacao            |
| email_validacoes           |
| habilidade                 |
| interesse                  |
| ong                        |
| perfil                     |
| perfil_habilidade          |
| perfil_habilidades         |
| perfil_interesse           |
| perfil_interesses          |
| perfis                     |
| termo_compromisso          |
| termos_compromisso         |
| voluntario_pf              |
| voluntario_pj              |
+----------------------------+
22 rows in set (0.00 sec)

mysql> 
```
# Link para o vídeo
> Vídeo no YouTube: https://youtu.be/8lW4ZurS_0Q?si=Uc1TxDmAAJnYJjv4


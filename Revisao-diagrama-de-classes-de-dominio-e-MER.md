# 🎯 Foco da Entrega

Nesta etapa, o foco principal foi o polimento e a consolidação do Diagrama de Classes de Domínio, preparando-o para o mapeamento direto para o Modelo Entidade-Relacionamento (MER) e, consequentemente, para o esquema final do banco de dados.


# :eagle: Diagrama de Classes de Domínio Revisado
- **Autor:** Ryan Ledo

## :rocket:  Melhorias em Relação ao Modelo Inicial

Esta revisão consolida o Diagrama de Classes de Domínio com foco na **Persistência de Dados** e no **Mapeamento Objeto-Relacional (ORM)**:

1.  **Introdução da Superclasse `Pessoa`:** Aplica o princípio da **Abstração** e **Herança** do paradigma Orientado a Objetos (OO). Isso facilita o mapeamento para o Modelo Entidade-Relacionamento.
2.  **Normalização de Habilidades e Interesses:** Os atributos multivalorados (Listas) foram substituídos por entidades (`Habilidade` e `Interesse`) com associações **N:M** com a classe `Perfil`. Essa normalização é essencial para evitar anomalias de persistência em um banco Relacional.
```mermaid
classDiagram
    Perfil "1" -- "*" Habilidade
    Perfil "1" -- "*" Interesse
```
- Modelo atual

3.  **Definição Explícita de Chaves Primárias (`id`) e Tipos:** A inclusão de `- Long id` em todas as entidades garante a identificação única e o mapeamento direto para Chaves Primárias (PK). Todos os atributos tiveram seus tipos de dados revisados para maior precisão.

```mermaid
classDiagram
    direction TB
    
    %% ========= SUPERCLASSE PESSOA =========
    class Pessoa {
        <<Abstract>>
        - Long id
        - String nome
        - String email
        - LocalDateTime dataCadastro
        - String status
    }

    %% ========= CLASSES CONCRETAS =========
    class VoluntarioPF {
        - String cpf
        - String sexo
        - LocalDate dataNascimento
        - String nacionalidade
        - String enderecoResidencial
        - String profissao
        - Integer score
    }

    class VoluntarioPJ {
        - String cnpj
        - String razaoSocial
        - String enderecoComercial
        - String representanteLegal
    }

    class ONG {
        - String cnpj
        - String razaoSocial
        - String missao
        - String enderecoComercial
        - String areaAtuacao
    }

    %% ========= CLASSES DE PROCESSO E ESTADO =========
    class Afiliacao {
        - Long id
        - LocalDateTime dataSolicitacao
        - LocalDateTime dataAprovacao
        - String status
        - String motivoRejeicao
    }

    class TermoCompromisso {
        - Long id
        - String versao
        - String conteudo
        - LocalDateTime dataAceite
        - Boolean aceito
    }

    class EmailValidacao {
        - Long id
        - String token
        - LocalDateTime dataEnvio
        - LocalDateTime dataExpiracao
        - Boolean utilizado
    }

    class ContaAcesso {
        - Long id
        - String login
        - String senhaHash
        - LocalDateTime dataCriacao
        - Boolean ativo
    }

    %% ========= CLASSES DE PERFIL E CARACTERÍSTICAS =========
    class Perfil {
        - Long id
        - String tipoPerfil
    }

    class Habilidade {
        - Long id
        - String nome
        - String categoria
    }

    class Interesse {
        - Long id
        - String nome
        - String area
    }

    %% ========= CLASSES DE DOCUMENTOS E VALIDAÇÕES =========
    class Certidao {
        - Long id
        - String tipo
        - String numero
        - LocalDate dataEmissao
        - LocalDate dataValidade
        - String arquivoPath
        - Boolean valido
    }

    %% ========= CLASSES OPERACIONAIS =========
    class RepresentanteRede {
        - Long id
        - String nome
        - String email
        - String matricula
    }

    class Campanha {
        - Long id
        - String titulo
        - String descricao
        - LocalDate dataInicio
        - LocalDate dataFim
        - String status
    }

    class Recomendacao {
        - Long id
        - LocalDateTime dataRecomendacao
        - Integer compatibilidade
    }

    %% ===== HERANÇA =====
    Pessoa <|-- VoluntarioPF
    Pessoa <|-- VoluntarioPJ
    Pessoa <|-- ONG

    %% ===== ASSOCIAÇÕES PRINCIPAIS =====
    Pessoa "1" -- "1" Afiliacao : possui
    Pessoa "1" -- "1" Perfil : tem
    Pessoa "1" -- "1" TermoCompromisso : aceita
    Pessoa "1" -- "*" EmailValidacao : valida
    Pessoa "0..1" -- "0..1" ContaAcesso : acessa

    %% ===== ASSOCIAÇÕES DE PERFIL =====
    Perfil "1" -- "*" Habilidade : contém
    Perfil "1" -- "*" Interesse : contém

    %% ===== ASSOCIAÇÕES DE ONG =====
    ONG "1" -- "*" Certidao : fornece
    ONG "1" -- "*" Campanha : possui

    %% ===== ASSOCIAÇÕES DE VOLUNTÁRIO PJ =====
    VoluntarioPJ "1" -- "*" Certidao : apresenta

    %% ===== ASSOCIAÇÕES DE APROVAÇÃO =====
    RepresentanteRede "1" -- "*" Afiliacao : aprova
    RepresentanteRede "1" -- "*" Recomendacao : faz

    %% ===== ASSOCIAÇÕES DE RECOMENDAÇÃO =====
    Recomendacao "1" -- "*" Campanha : inclui
    Recomendacao "1" -- "*" ONG : indica
    Recomendacao "1" -- "1" Pessoa : para
```

# :mag_right: Modelo Entidade-Relacionamento MER

1. **PDF abaixo do modelo conceitual:**
[brModelopdf.pdf](https://github.com/user-attachments/files/23224181/brModelopdf.pdf)

2. **PDF abaixo do modelo lógico:**
[modelológico.pdf](https://github.com/user-attachments/files/23224322/modelologico.pdf)

3. **Script gerado com base no modelo lógico:**
[BANCO DE DADOS REDE MAIS SOCIAL.txt](https://github.com/user-attachments/files/23435227/BANCO.DE.DADOS.REDE.MAIS.SOCIAL.txt)

4. **Link para o vídeo:**
https://youtu.be/ZAg9NlSHBWs?si=PPoiBPyZS_oCkbss





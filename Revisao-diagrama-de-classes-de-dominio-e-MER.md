# 🎯 Foco da Entrega

Nesta etapa, o foco principal foi o polimento e a consolidação do Diagrama de Classes de Domínio, preparando-o para o mapeamento direto para o Modelo Entidade-Relacionamento (MER) e, consequentemente, para o esquema final do banco de dados.


# :eagle: Diagrama de Classes de Domínio Revisado
- **Autor:** Ryan Ledo

## :rocket:  Melhorias em Relação ao Modelo Inicial

Esta revisão consolida o Diagrama de Classes de Domínio com foco na **Persistência de Dados** e no **Mapeamento Objeto-Relacional (ORM)**:

1.  **Introdução da Superclasse `Pessoa`:** Aplica o princípio da **Abstração** e **Herança** do paradigma Orientado a Objetos (OO). Isso facilita o mapeamento para o Modelo Entidade-Relacionamento.
2.  **Normalização de Habilidades e Interesses:** Os atributos multivalorados (Listas) foram substituídos por entidades (`Habilidade` e `Interesse`) com associações **N:M** com a classe `Perfil`. Essa normalização é essencial para evitar anomalias de persistência em um banco Relacional.
3.  **Definição Explícita de Chaves Primárias (`id`) e Tipos:** A inclusão de `- Long id` em todas as entidades garante a identificação única e o mapeamento direto para Chaves Primárias (PK). Todos os atributos tiveram seus tipos de dados revisados para maior precisão.

```mermaid
classDiagram
    class Pessoa {
        <<Abstract>>
        - Long id
        - String email
        - String nome
        - String situacao
        - LocalDateTime dataCadastro
    }

    class Candidato {
        - String cpfOuCnpj
        - String sexo
        - LocalDate dataNascimento
        - String nacionalidade
        - String enderecoResidencial
        - String enderecoComercial
        - String profissao
    }

    class Voluntario {
        - String tipoVoluntario
    }

    class VoluntarioPF {
        - Integer score
    }

    class VoluntarioPJ {
        - String representanteLegal
    }

    class ONG {
        - String cnpj
        - String missao
        - String areaAtuacao
    }

    class Afiliacao {
        - Long id
        - String status
        - LocalDateTime dataSolicitacao
        - LocalDateTime dataAprovacao
        - String motivoRejeicao
    }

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

    class Certidao {
        - Long id
        - String tipo
        - String numero
        - LocalDate dataEmissao
        - LocalDate dataValidade
        - String arquivoPath
        - Boolean valido
    }

    class TermoCompromisso {
        - Long id
        - String versao
        - String conteudo
        - LocalDateTime dataAceite
        - Boolean aceito
    }

    class ContaAcesso {
        - Long id
        - String login
        - String senhaHash
        - LocalDateTime dataCriacao
        - Boolean ativo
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

    %% RELACIONAMENTOS DE HERANÇA
    Pessoa <|-- Candidato
    Candidato <|-- Voluntario
    Candidato <|-- ONG
    Voluntario <|-- VoluntarioPF
    Voluntario <|-- VoluntarioPJ

    %% RELACIONAMENTOS DE COMPOSIÇÃO/ASSOCIAÇÃO
    Candidato "1" -- "1" Afiliacao : possui
    Candidato "1" -- "1" Perfil : tem
    Candidato "1" -- "1" TermoCompromisso : aceita
    Candidato "1" -- "1" ContaAcesso : acessa
    
    VoluntarioPJ "1" -- "*" Certidao : apresenta
    ONG "1" -- "*" Certidao : fornece
    ONG "1" -- "*" Campanha : possui
    
    Perfil "1" -- "*" Habilidade : contém
    Perfil "1" -- "*" Interesse : contém
    
    Recomendacao "1" -- "*" Campanha : inclui
    Recomendacao "1" -- "*" ONG : indica
```

# :mag_right: Modelo Entidade-Relacionamento MER




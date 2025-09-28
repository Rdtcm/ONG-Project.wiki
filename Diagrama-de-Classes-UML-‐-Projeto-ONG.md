```mermaid
classDiagram

class Candidato {
    - String email
    - String cpfOuCnpj
    - String nome
    - String sexo
    - LocalDate dataNascimento
    - String nacionalidade
    - String enderecoResidencial
    - String enderecoComercial
    - String profissao
    - String situacao
    - LocalDateTime dataSolicitacao
}

class Voluntario {
    - String tipo
}

class VoluntarioPF {
    - int score
}

class VoluntarioPJ {
    - String representanteLegal
}

class ONG {
    - String missao
    - String cnpj
}

class Afiliacao {
    - String status
    - LocalDateTime dataAprovacao
    - String motivoRejeicao

}

class Perfil {
    - List~String~ habilidades
    - List~String~ interesses
}

class Certidao {
    - String tipo
    - LocalDate dataEmissao
    - boolean valido
}

class TermoCompromisso {
    - String conteudo
    - LocalDateTime dataAceite
}

class EmailValidacao {
    - String token
    - LocalDateTime dataEnvio
    - LocalDateTime validoAte
    - boolean utilizado
 
}

class ContaAcesso {
    - String login
    - String senha
    - LocalDateTime dataCriacao

}

class Representante {
    - String nome
    - String email
    - String id

}

class Campanha {
    - String titulo
    - String descricao
    - LocalDate dataInicio
    - LocalDate dataFim
}

class Notificacao {
    - String destinatario
    - String assunto
    - String mensagem
    - LocalDateTime dataEnvio

}

class Recomendacao {
    - LocalDateTime dataRecomendacao
}

Candidato <|-- Voluntario
Candidato <|-- ONG
Voluntario <|-- VoluntarioPF
Voluntario <|-- VoluntarioPJ
Candidato "1" -- "1" Afiliacao : possui
Candidato "1" -- "1" Perfil : tem
Candidato "1" -- "1" TermoCompromisso : aceita
Candidato "1" -- "1" EmailValidacao : valida
Candidato "1" -- "1" ContaAcesso : autentica
VoluntarioPJ "1" -- "*" Certidao : apresenta
ONG "1" -- "*" Certidao : fornece
Representante "1" -- "*" Afiliacao : aprova
Representante "1" -- "*" Recomendacao : emite
Recomendacao "1" -- "*" Campanha : recomenda
Recomendacao "1" -- "*" ONG : sugere
Afiliacao "1" -- "*" Notificacao : gera
``` 
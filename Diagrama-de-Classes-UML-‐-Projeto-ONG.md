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
    + solicitarAfiliacao()
    + preencherDadosIdentificacao()
    + preencherPerfil()
    + aceitarTermo()
    + validarEmail()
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
    + aprovar()
    + rejeitar()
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
    + enviarEmail()
    + validar()
}

class ContaAcesso {
    - String login
    - String senha
    - LocalDateTime dataCriacao
    + gerarLogin()
    + gerarSenha()
}

class Representante {
    - String nome
    - String email
    - String id
    + aprovarAfiliacao()
    + rejeitarAfiliacao()
    + recomendarONG()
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
    + enviar()
}

class Recomendacao {
    - LocalDateTime dataRecomendacao
}

Candidato <|-- Voluntario
Candidato <|-- ONG
Voluntario <|-- VoluntarioPF
Voluntario <|-- VoluntarioPJ
Candidato "1" -- "1" Afiliacao
Candidato "1" -- "1" Perfil
Candidato "1" -- "1" TermoCompromisso
Candidato "1" -- "1" EmailValidacao
Candidato "1" -- "1" ContaAcesso
VoluntarioPJ "1" -- "*" Certidao
ONG "1" -- "*" Certidao
Representante "1" -- "*" Afiliacao
Representante "1" -- "*" Recomendacao
Recomendacao "1" -- "*" Campanha
Recomendacao "1" -- "*" ONG
Afiliacao "1" -- "*" Notificacao
```
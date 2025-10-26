# 🎯 Foco da Entrega

Nesta entrega o foco foi desenvolver o diagrama de classes de projeto e o diagrama de sequencia para os casos de uso UC002 - Solicita Afiliação e UC003 - Aprova Afiliação


## 📘 OBSERVAÇÕES DE DESIGN:
- Autor: Ryan Ledo
- Curso: Ciência da Computação



### Evolução do Diagrama de Classes:
- **Entrega Inicial**: Apenas classes de domínio (Candidato, Voluntario, ONG...)
- **Entrega Atual**: Adicionei classes de serviço para separar melhor as responsabilidades de cada classe

### Justificativa das Classes de Serviço:
- **Atendimento às Regras de Negócio**: RN1-RN5 exigem validações que sao complexas
- **Separação de Responsabilidades**: Cada serviço tem uma responsabilidade única
- **Manutenção**: Facilita futuras alterações e testes
- **Coesão**: Classes focadas em propósitos específicos. Facil de visualizar o que cada classe faz

### Classes de Serviço Adicionadas:
- `ServicoValidacao` → Validações de formulários e certificados
- `ServicoEmail` → Gerenciamento de emails e tokens
- `ServicoAfiliacao` → Controle de status e aprovações
- `ServicoRecomendacao` → Algoritmos de matching ONG-Voluntário



# ⚙️ UC002 - Solicita Afiliação


**Autor:** Ryan Ledo

#### diagrama de classes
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

    %% Classes específicas para UC002
    class FormularioIdentificacao {
        - String nome
        - String sexo
        - LocalDate dataNascimento
        - String nacionalidade
        - String enderecoResidencial
        - String enderecoComercial
        - String profissao
        + validarDados() boolean
    }

    class FormularioPerfil {
        - List~String~ habilidades
        - List~String~ interesses
        + validarDados() boolean
    }

    %% Classes de Serviço para UC002
    class ServicoCandidato {
        + buscarPorEmailCPF(String email, String cpfOuCnpj) Candidato
        + criarCandidato(Candidato candidato) boolean
        + atualizarCandidato(Candidato candidato) boolean
        + validarEmailExistente(String email) boolean
    }

    class ServicoValidacao {
        + validarFormularioIdentificacao(FormularioIdentificacao form) boolean
        + validarFormularioPerfil(FormularioPerfil form) boolean
        + validarCertidoes(List~Certidao~ certidoes) boolean
    }

    class ServicoTermo {
        + obterTermoCompromisso() TermoCompromisso
        + registrarAceite(Long idCandidato, boolean aceite) boolean
    }

    class ServicoEmail {
        + enviarEmailValidacao(String email, String token) boolean
        + validarToken(String token) boolean
    }

    class ServicoAfiliacao {
        + atualizarStatus(Long idCandidato, String status) boolean
        + obterStatus(Long idCandidato) String
    }

    class InterfaceSistema {
        + exibirFormularioInicial()
        + exibirFormularioIdentificacao()
        + exibirFormularioPerfil()
        + exibirTermoCompromisso()
        + exibirMensagemValidacaoEmail()
    }

    %% Relacionamentos de Herança
    Candidato <|-- Voluntario
    Candidato <|-- ONG
    Voluntario <|-- VoluntarioPF
    Voluntario <|-- VoluntarioPJ

    %% Relacionamentos de Composição/Associação
    Candidato "1" -- "1" Afiliacao : possui
    Candidato "1" -- "1" Perfil : tem
    Candidato "1" -- "1" TermoCompromisso : aceita
    Candidato "1" -- "1" EmailValidacao : valida
    Candidato "1" -- "1" ContaAcesso : autentica
    VoluntarioPJ "1" -- "*" Certidao : apresenta
    ONG "1" -- "*" Certidao : fornece
    
    %% Relacionamentos específicos para UC002
    Candidato "1" -- "1" FormularioIdentificacao : preenche
    Candidato "1" -- "1" FormularioPerfil : preenche
    
    %% Relacionamentos com Serviços
    InterfaceSistema ..> ServicoCandidato : usa
    InterfaceSistema ..> ServicoValidacao : usa
    InterfaceSistema ..> ServicoTermo : usa
    InterfaceSistema ..> ServicoEmail : usa
    InterfaceSistema ..> ServicoAfiliacao : usa
    ServicoEmail ..> EmailValidacao : gerencia
```



#### diagrama de sequencia
```mermaid
sequenceDiagram
    actor V as Voluntário
    participant UI as InterfaceSistema
    participant SC as ServicoCandidato
    participant SV as ServicoValidacao
    participant ST as ServicoTermo
    participant SE as ServicoEmail
    participant SA as ServicoAfiliacao

    Note over V, SA: Fluxo Principal - Solicitação de Afiliação

    V->>UI: acessarPaginaAfiliação()
    UI-->>V: exibirFormularioInicial()

    V->>UI: informarEmailCPF(email, cpfOuCnpj)
    UI->>SC: buscarPorEmailCPF(email, cpfOuCnpj)
    alt Email/CPF já existe
        SC-->>UI: Candidato existente
        UI-->>V: exibirMensagemErro("Já existe cadastro")
    else Email/CPF não existe
        SC-->>UI: null
        UI-->>V: exibirFormularioIdentificacao()
    end

    V->>UI: preencherFormularioIdentificacao(dados)
    UI->>SV: validarFormularioIdentificacao(dados)
    alt Dados inválidos
        SV-->>UI: false com lista de erros
        UI-->>V: exibirErrosFormulario(erros)
    else Dados válidos
        SV-->>UI: true
        UI->>SC: criarCandidato(dados)
        SC-->>UI: confirmação
        
        %% MELHORIA 1: Fluxo Alternativo - Candidato é CNPJ
        alt Candidato é CNPJ
            UI-->>V: exibirTelaCertidoesRepresentante()
            V->>UI: anexarCertidoes(certidoes)
            V->>UI: preencherDadosRepresentante(dadosRepresentante)
            UI->>SV: validarCertidoes(certidoes)
            UI->>SV: validarDadosRepresentante(dadosRepresentante)
            SV-->>UI: true
            UI->>SC: atualizarCandidatoComCertidoes(certidoes, dadosRepresentante)
            SC-->>UI: confirmação
        end
        
        UI-->>V: exibirFormularioPerfil()
    end

    V->>UI: preencherFormularioPerfil(habilidades, interesses)
    UI->>SV: validarFormularioPerfil(dados)
    alt Dados inválidos
        SV-->>UI: false com lista de erros
        UI-->>V: exibirErrosFormulario(erros)
    else Dados válidos
        SV-->>UI: true
        UI->>SC: atualizarCandidato(perfil)
        SC-->>UI: confirmação
        UI->>ST: obterTermoCompromisso()
        ST-->>UI: TermoCompromisso
        UI-->>V: exibirTermoCompromisso(termo)
    end

    %% MELHORIA 2: Fluxo Alternativo - Não Aceite das Diretrizes
    alt Aceita Termo
        V->>UI: aceitarTermoCompromisso()
        UI->>ST: registrarAceite(idCandidato, true)
        ST-->>UI: confirmação
        
        UI->>SA: atualizarStatus(idCandidato, "Aguardando Validação")
        SA-->>UI: confirmação
        
        UI->>SE: enviarEmailValidacao(email)
        SE->>SE: gerarTokenValidacao()
        SE-->>UI: confirmação
        
        UI-->>V: exibirMensagemValidacaoEmail()

        Note over V, SA: Fluxo de Validação de Email
        V->>SE: clicarLinkValidacao(token)
        SE->>SE: validarToken(token)
        SE-->>SE: token válido
        SE->>SA: atualizarStatus(idCandidato, "Aguardando Aprovação")
        SA-->>SE: confirmação
        SE-->>V: exibirMensagemSucessoValidacao()
    else Não Aceita Termo
        V->>UI: rejeitarTermoCompromisso()
        UI->>ST: registrarAceite(idCandidato, false)
        ST-->>UI: confirmação
        
        UI->>SA: atualizarStatus(idCandidato, "Bloqueado")
        SA-->>UI: confirmação
        
        UI-->>V: exibirMensagemEncerramentoProcesso()
        UI-->>V: exibirTelaInicial()
    end
```

# ⚙️ UC003 - Aprova Afiliação

**Autor:** Ryan Ledo

#### diagrama de classes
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

    %% Classes de Serviço (adicionadas para complementar)
    class ServicoCandidato {
        + findCandidatosByStatus(String status) List~Candidato~
        + getCandidatoCompleto(Long id) Candidato
        + getCandidato(Long id) Candidato
    }

    class ServicoAfiliacao {
        + getAfiliacao(Long idCandidato) Afiliacao
        + aprovarAfiliacao(Long idCandidato)
        + reprovarAfiliacao(Long idCandidato, String motivo)
        + atualizarStatus(Long idCandidato, String status)
        + setDataAprovacao(Long idCandidato, LocalDateTime data)
    }

    class ServicoPerfil {
        + getPerfil(Long idCandidato) Perfil
    }

    class ServicoRecomendacao {
        + gerarRecomendacoes(Long idCandidato, String perfil) List~Recomendacao~
        + buscarONGsCompatíveis(String perfil) List~ONG~
        + buscarCampanhasCompatíveis(String perfil) List~Campanha~
        + salvarRecomendacoes(Long idCandidato, List~Recomendacao~ recomendacoes)
    }

    class ServicoLogin {
        + gerarContaAcesso(Long idCandidato) ContaAcesso
        + criarLoginSenha() ContaAcesso
    }

    class ServicoNotificacao {
        + enviarEmailCredenciais(Long idCandidato, ContaAcesso conta)
        + enviarEmailAprovacao(Long idCandidato, List~Recomendacao~ recomendacoes)
        + enviarEmailRejeicao(Long idCandidato, String motivo)
    }

    class InterfaceSistema {
        + buscarCandidatosPendentes() List~Candidato~
        + selecionarCandidato(Long id) Candidato
        + solicitarAprovacao(Long idCandidato)
        + solicitarReprovacao(Long idCandidato, String motivo)
        + definirPerfilVoluntario(String tipoPerfil)
        + solicitarRecomendacaoONG()
        + confirmarRecomendacoes()
    }

    %% Relacionamentos de Herança
    Candidato <|-- Voluntario
    Candidato <|-- ONG
    Voluntario <|-- VoluntarioPF
    Voluntario <|-- VoluntarioPJ

    %% Relacionamentos de Composição/Associação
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

    %% Relacionamentos com Serviços
    InterfaceSistema ..> ServicoCandidato : usa
    InterfaceSistema ..> ServicoAfiliacao : usa
    InterfaceSistema ..> ServicoPerfil : usa
    InterfaceSistema ..> ServicoRecomendacao : usa
    InterfaceSistema ..> ServicoLogin : usa
    InterfaceSistema ..> ServicoNotificacao : usa
```

#### diagrama de sequencia
```mermaid
sequenceDiagram
    actor R as Representante R+S
    participant UI as InterfaceSistema
    participant SC as ServicoCandidato
    participant SA as ServicoAfiliacao
    participant SP as ServicoPerfil
    participant SR as ServicoRecomendacao
    participant SL as ServicoLogin
    participant SN as ServicoNotificacao

    Note over R, SN: Fluxo Principal - Aprovação de Afiliação

    R->>UI: buscarCandidatosPendentes()
    UI->>SC: findCandidatosByStatus("Aguardando aprovação")
    SC-->>UI: lista~Candidato~
    UI-->>R: exibe lista candidatos

    R->>UI: selecionarCandidato(idCandidato)
    UI->>SC: getCandidatoCompleto(idCandidato)
    SC->>SC: getCandidato(idCandidato)
    SC->>SP: getPerfil(idCandidato)
    SC->>SA: getAfiliacao(idCandidato)
    SC-->>UI: Candidato + Perfil + Afiliacao
    UI-->>R: exibe informações detalhadas

    %% MELHORIA 3: Fluxo Alternativo - Candidato Reprovado
    alt Candidato Aprovado
        R->>UI: solicitarAprovacao(idCandidato)
        UI->>SA: aprovarAfiliacao(idCandidato)
        SA->>SA: atualizarStatus("Aprovado")
        SA->>SA: setDataAprovacao(now())
        
        UI->>SP: getPerfil(idCandidato)
        SP-->>UI: Perfil
        UI-->>R: exibe perfil, habilidades, interesses

        R->>UI: definirPerfilVoluntario(tipoPerfil)
        R->>UI: solicitarRecomendacaoONG()
        
        UI->>SR: gerarRecomendacoes(idCandidato, perfil)
        SR->>SR: buscarONGsCompatíveis(perfil)
        SR->>SR: buscarCampanhasCompatíveis(perfil)
        SR-->>UI: lista~Recomendacao~
        UI-->>R: exibe ONGs e campanhas recomendadas

        R->>UI: confirmarRecomendacoes()
        UI->>SR: salvarRecomendacoes(idCandidato, recomendacoes)
        
        UI->>SL: gerarContaAcesso(idCandidato)
        SL->>SL: criarLoginSenha()
        SL-->>UI: ContaAcesso
        
        UI->>SN: enviarEmailCredenciais(idCandidato, ContaAcesso)
        UI->>SN: enviarEmailAprovacao(idCandidato, recomendacoes)
        
        SN-->>UI: confirmação
        UI-->>R: "Aprovação realizada com sucesso"
    else Candidato Reprovado
        R->>UI: solicitarReprovacao(idCandidato)
        UI->>SA: reprovarAfiliacao(idCandidato)
        SA->>SA: atualizarStatus("Rejeitado")
        SA-->>UI: confirmação
        
        UI-->>R: solicitarMotivoRejeicao()
        R->>UI: informarMotivoRejeicao(motivo)
        UI->>SA: registrarMotivoRejeicao(idCandidato, motivo)
        SA-->>UI: confirmação
        
        UI->>SN: enviarEmailRejeicao(idCandidato, motivo)
        SN-->>UI: confirmação
        
        UI-->>R: exibirMensagemRejeicaoSucesso()
    end
```

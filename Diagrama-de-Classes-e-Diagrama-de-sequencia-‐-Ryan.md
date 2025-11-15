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
    class ControllerAfiliacao {
        + verificarEmailCPF(String email, String cpfOuCnpj) Candidato
        + processarFormularioIdentificacao(FormularioIdentificacao form) Candidato
        + processarFormularioPerfil(FormularioPerfil form) Perfil
        + obterTermoCompromisso() TermoCompromisso
        + registrarAceite(Long idCandidato, boolean aceite) boolean
        + validarEmail(String token) boolean
        + atualizarStatus(Long idCandidato, String status) boolean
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
    
    %% Relacionamentos com controller
    InterfaceSistema ..> ControllerAfiliacao : usa
    ControllerAfiliação ..> Candidato : gerencia
    ControllerAfiliação ..> Perfil : atualiza
    ControllerAfiliação ..> Afiliacao : atualiza status
    ControllerAfiliação ..> TermoCompromisso : carrega
    ControllerAfiliação ..> EmailValidacao : valida
```



#### diagrama de sequencia
```mermaid
sequenceDiagram
    actor V as Voluntário
    participant UI as InterfaceSistema
    participant C as ControllerAfiliacao
    participant Clist as ListaCandidatos
    participant VA as Validacao
    participant T as Termo
    participant E as Email
    participant A as Afiliacao

    Note over V, C: Fluxo Principal - Solicitação de Afiliação

    V->>UI: acessarPaginaAfiliação()
    UI-->>V: exibirFormularioInicial()

    V->>UI: informarEmailCPF(email, cpfOuCnpj)
    UI->>C: buscarPorEmailCPF(email, cpfOuCnpj)
    C->>Clist: consultar(email, cpfOuCnpj)
    Clist-->>C: candidato ou null

    alt Email/CPF já existe
        C-->>UI: Candidato existente
        UI-->>V: exibirMensagemErro("Já existe cadastro")
    else Email/CPF não existe
        C-->>UI: null
        UI-->>V: exibirFormularioIdentificacao()
    end

    V->>UI: preencherFormularioIdentificacao(dados)
    UI->>C: validarFormularioIdentificacao(dados)
    C->>VA: validarDados(dados)
    VA-->>C: válido ou erros

    alt Dados inválidos
        C-->>UI: erros
        UI-->>V: exibirErrosFormulario(erros)
    else Dados válidos
        C-->>UI: ok
        UI->>C: criarCandidato(dados)
        C->>Clist: salvarCandidato(dados)
        Clist-->>C: confirmação

        alt Candidato é CNPJ
            UI-->>V: exibirTelaCertidoesRepresentante()
            V->>UI: anexarCertidoes(certidoes)
            V->>UI: preencherDadosRepresentante(dadosRepresentante)
            UI->>C: validarCertidoes(certidoes)
            C->>VA: validarCertidoes(certidoes)
            VA-->>C: ok

            UI->>C: validarDadosRepresentante(dadosRepresentante)
            C->>VA: validarDados(dadosRepresentante)
            VA-->>C: ok

            UI->>C: atualizarCandidatoComCertidoes(...)
            C->>Clist: atualizarCandidato(...)
            Clist-->>C: confirmação
        end
        
        UI-->>V: exibirFormularioPerfil()
    end

    V->>UI: preencherFormularioPerfil(habilidades, interesses)
    UI->>C: validarFormularioPerfil(dadosPerfil)
    C->>VA: validarDados(dadosPerfil)
    VA-->>C: válido ou erros

    alt Dados inválidos
        C-->>UI: erros
        UI-->>V: exibirErrosFormulario(erros)
    else Dados válidos
        C-->>UI: ok
        UI->>C: atualizarCandidato(perfil)
        C->>Clist: atualizarCandidato(perfil)
        Clist-->>C: confirmação

        UI->>C: obterTermoCompromisso()
        C->>T: carregarTermo()
        T-->>C: termo
        C-->>UI: termo
        UI-->>V: exibirTermoCompromisso(termo)
    end

    alt Aceita Termo
        V->>UI: aceitarTermoCompromisso()
        UI->>C: registrarAceite(true)
        
        %% ALTERAÇÃO DE STATUS via Afiliacao
        C->>A: atualizarStatus(idCandidato, "Aguardando Validação")
        A-->>C: confirmação

        UI->>C: enviarEmailValidacao(email)
        C->>E: gerarTokenValidacao()
        E-->>C: token
        C->>E: enviarEmail(token)
        E-->>C: ok

        UI-->>V: exibirMensagemValidacaoEmail()

        Note over V, C: Fluxo de Validação de Email
        V->>C: clicarLinkValidacao(token)
        C->>E: validarToken(token)
        E-->>C: válido

        %% AQUI Afiliacao também intervém
        C->>A: atualizarStatus(idCandidato, "Aguardando Aprovação")
        A-->>C: confirmação

        C-->>V: exibirMensagemSucessoValidacao()

    else Não Aceita Termo
        V->>UI: rejeitarTermoCompromisso()
        UI->>C: registrarAceite(false)

        %% STATUS BLOQUEADO
        C->>A: atualizarStatus(idCandidato, "Bloqueado")
        A-->>C: confirmação
        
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

   class ControllerAfiliacao {
        + findCandidatosByStatus(String status) List~Candidato~
        + getCandidatoCompleto(Long id) Candidato
        + getCandidato(Long id) Candidato
        
        + getAfiliacao(Long idCandidato) Afiliacao
        + aprovarAfiliacao(Long idCandidato)
        + reprovarAfiliacao(Long idCandidato, String motivo)
        + atualizarStatus(Long idCandidato, String status)
        + setDataAprovacao(Long idCandidato, LocalDateTime data)

        + getPerfil(Long idCandidato) Perfil

        + gerarRecomendacoes(Long idCandidato, String perfil) List~Recomendacao~
        + buscarONGsCompatíveis(String perfil) List~ONG~
        + buscarCampanhasCompatíveis(String perfil) List~Campanha~
        + salvarRecomendacoes(Long idCandidato, List~Recomendacao~ recomendacoes)

        + gerarContaAcesso(Long idCandidato) ContaAcesso
        + criarLoginSenha() ContaAcesso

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

    %% RELACIONAMENTO INTERFACE → CONTROLLER
    InterfaceSistema ..> ControllerAfiliacao : usa
```

#### diagrama de sequencia
```mermaid
sequenceDiagram
    actor R as Representante R+S
    participant UI as InterfaceSistema
    participant CC as CandidatoController
    participant CA as AfiliacaoController
    participant CP as PerfilController
    participant CR as RecomendacaoController
    participant CL as LoginController
    participant CN as NotificacaoController

    Note over R, CN: Fluxo Principal - Aprovação de Afiliação

    R->>UI: buscarCandidatosPendentes()
    UI->>CC: findCandidatosByStatus("Aguardando aprovação")
    CC-->>UI: lista~Candidato~
    UI-->>R: exibe lista candidatos

    R->>UI: selecionarCandidato(idCandidato)
    UI->>CC: getCandidatoCompleto(idCandidato)
    CC->>CC: getCandidato(idCandidato)
    CC->>CP: getPerfil(idCandidato)
    CC->>CA: getAfiliacao(idCandidato)
    CC-->>UI: Candidato + Perfil + Afiliacao
    UI-->>R: exibe informações detalhadas

    %% MELHORIA 3: Fluxo Alternativo - Candidato Reprovado
    alt Candidato Aprovado
        R->>UI: solicitarAprovacao(idCandidato)
        UI->>CA: aprovarAfiliacao(idCandidato)
        CA->>CA: atualizarStatus("Aprovado")
        CA->>CA: setDataAprovacao(now())
        
        UI->>CP: getPerfil(idCandidato)
        CP-->>UI: Perfil
        UI-->>R: exibe perfil, habilidades, interesses

        R->>UI: definirPerfilVoluntario(tipoPerfil)
        R->>UI: solicitarRecomendacaoONG()
        
        UI->>CR: gerarRecomendacoes(idCandidato, perfil)
        CR->>CR: buscarONGsCompatíveis(perfil)
        CR->>CR: buscarCampanhasCompatíveis(perfil)
        CR-->>UI: lista~Recomendacao~
        UI-->>R: exibe ONGs e campanhas recomendadas

        R->>UI: confirmarRecomendacoes()
        UI->>CR: salvarRecomendacoes(idCandidato, recomendacoes)
        
        UI->>CL: gerarContaAcesso(idCandidato)
        CL->>CL: criarLoginSenha()
        CL-->>UI: ContaAcesso
        
        UI->>CN: enviarEmailCredenciais(idCandidato, ContaAcesso)
        UI->>CN: enviarEmailAprovacao(idCandidato, recomendacoes)
        
        CN-->>UI: confirmação
        UI-->>R: "Aprovação realizada com sucesso"
    else Candidato Reprovado
        R->>UI: solicitarReprovacao(idCandidato)
        UI->>CA: reprovarAfiliacao(idCandidato)
        CA->>CA: atualizarStatus("Rejeitado")
        CA-->>UI: confirmação
        
        UI-->>R: solicitarMotivoRejeicao()
        R->>UI: informarMotivoRejeicao(motivo)
        UI->>CA: registrarMotivoRejeicao(idCandidato, motivo)
        CA-->>UI: confirmação
        
        UI->>CN: enviarEmailRejeicao(idCandidato, motivo)
        CN-->>UI: confirmação
        
        UI-->>R: exibirMensagemRejeicaoSucesso()
    end
```

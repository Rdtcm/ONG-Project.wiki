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
    direction TB
    
    %% ========= CLASSES DE DOMÍNIO =========
    class Candidato {
        - Long id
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
        - List~Certidao~ certidoes
        + validarDadosIdentificacao() Boolean
        + adicionarCertidoes(certidoes List~Certidao~)
        + definirRepresentanteLegal(representante String)
    }

    class Afiliacao {
        - Long id
        - String status
        - LocalDateTime dataSolicitacao
        - LocalDateTime dataAprovacao
        - String motivoRejeicao
        + aprovar()
        + reprovar(motivo String)
        + atualizarStatus(novoStatus String)
    }

    class Perfil {
        - Long id
        - List~String~ habilidades
        - List~String~ interesses
        - String tipoPerfil
        + adicionarHabilidades(habilidades List~String~)
        + adicionarInteresses(interesses List~String~)
        + validarPerfil() Boolean
    }

    class TermoCompromisso {
        - Long id
        - String versao
        - String conteudo
        - LocalDateTime dataAceite
        - Boolean aceito
        + obterTermoVigente() TermoCompromisso
        + registrarAceite(dataAceite LocalDateTime)
    }

    class EmailValidacao {
        - Long id
        - String token
        - LocalDateTime dataEnvio
        - LocalDateTime dataExpiracao
        - Boolean utilizado
        + gerarToken() String
        + validarToken(token String) Boolean
        + marcarComoUtilizado()
    }

    class Certidao {
        - Long id
        - String tipo
        - String numero
        - LocalDate dataEmissao
        - LocalDate dataValidade
        - String arquivoPath
        - Boolean valido
        + validarCertidao() Boolean
    }

    %% ========= CLASSES DE PROJETO =========
    class CandidatoRepository {
        <<Repository>>
        + buscarPorEmailCPF(email String, cpfOuCnpj String) Candidato
        + salvar(candidato Candidato) Long
        + atualizar(candidato Candidato) Boolean
        + buscarPorStatus(status String) List~Candidato~
    }

    class AfiliacaoService {
        <<Service>>
        + solicitarAfiliacao(candidato Candidato) Afiliacao
        + aprovarAfiliacao(candidatoId Long) Boolean
        + reprovarAfiliacao(candidatoId Long, motivo String) Boolean
        + atualizarStatus(candidatoId Long, status String) Boolean
    }

    class EmailService {
        <<Service>>
        + enviarEmailValidacao(email String, token String) Boolean
        + enviarEmailAprovacao(email String) Boolean
        + enviarEmailReprovacao(email String, motivo String) Boolean
        + validarToken(token String) Boolean
    }

    class ValidacaoService {
        <<Service>>
        + validarDadosIdentificacao(dados Map~String, Object~) Boolean
        + validarDadosPerfil(dados Map~String, Object~) Boolean
        + validarCertidoes(certidoes List~Certidao~) Boolean
        + validarDocumentosPJ(dados Map~String, Object~) Boolean
    }

    class TermoService {
        <<Service>>
        + obterTermoVigente() TermoCompromisso
        + registrarAceite(candidatoId Long, aceite Boolean) Boolean
    }

    class AfiliacaoController {
        <<Controller>>
        + iniciarProcessoAfiliacao(email String, cpfOuCnpj String)
        + processarFormularioIdentificacao(dados Map~String, Object~)
        + processarFormularioPerfil(dados Map~String, Object~)
        + processarCertidoesPJ(certidoes List~Certidao~, dadosRepresentante Map~String, Object~)
        + processarAceiteTermo(aceite Boolean)
        + validarEmail(token String)
    }

    class InterfaceSistema {
        <<Boundary>>
        + exibirFormularioInicial()
        + exibirFormularioIdentificacao()
        + exibirFormularioPerfil()
        + exibirTelaCertidoes()
        + exibirTermoCompromisso(termo TermoCompromisso)
        + exibirMensagemValidacaoEmail()
        + exibirMensagemSucesso()
        + exibirErros(erros List~String~)
    }

    %% ========= RELACIONAMENTOS =========
    Candidato "1" -- "1" Afiliacao : possui
    Candidato "1" -- "1" Perfil : tem
    Candidato "1" -- "1" TermoCompromisso : aceita
    Candidato "1" -- "*" EmailValidacao : valida
    Candidato "1" -- "*" Certidao : apresenta
    
    AfiliacaoController --> CandidatoRepository
    AfiliacaoController --> AfiliacaoService
    AfiliacaoController --> EmailService
    AfiliacaoController --> ValidacaoService
    AfiliacaoController --> TermoService
    
    InterfaceSistema --> AfiliacaoController
    
    AfiliacaoService --> Afiliacao
    EmailService --> EmailValidacao
    TermoService --> TermoCompromisso
```



#### diagrama de sequencia
```mermaid
sequenceDiagram
    actor Voluntario as Voluntário
    participant UI as InterfaceSistema
    participant Controller as AfiliacaoController
    participant CandidatoRepo as CandidatoRepository
    participant Validacao as ValidacaoService
    participant AfiliacaoServ as AfiliacaoService
    participant EmailServ as EmailService
    participant TermoServ as TermoService
    participant Candidato as Candidato
    participant Afiliacao as Afiliacao
    participant Perfil as Perfil
    participant Termo as TermoCompromisso
    participant EmailValid as EmailValidacao

    Note over Voluntario, EmailValid: Fluxo Principal - Solicitação de Afiliação

    Voluntario->>UI: acessarSistema()
    UI->>Controller: iniciarProcessoAfiliacao()
    
    Voluntario->>UI: informarDadosIniciais(email, cpf)
    UI->>Controller: validarDadosIniciais(email, cpf)
    Controller->>CandidatoRepo: buscarPorEmailCPF(email, cpf)
    
    alt Email/CPF já existe
        CandidatoRepo-->>Controller: candidatoExistente
        Controller-->>UI: erroDadosExistentes()
        UI-->>Voluntario: exibirMensagemErro("Cadastro já existe")
    else Email/CPF não existe
        CandidatoRepo-->>Controller: null
        Controller-->>UI: exibirFormularioIdentificacao()
        UI-->>Voluntario: apresentarFormularioIdentificacao()
    end

    Voluntario->>UI: preencherFormularioIdentificacao(dados)
    UI->>Controller: processarFormularioIdentificacao(dados)
    Controller->>Validacao: validarDadosIdentificacao(dados)
    
    alt Dados inválidos
        Validacao-->>Controller: errosValidacao
        Controller-->>UI: errosValidacao(erros)
        UI-->>Voluntario: exibirErrosFormulario(erros)
    else Dados válidos
        Validacao-->>Controller: resultadoValido
        Controller->>CandidatoRepo: salvar(novoCandidato)
        Controller->>AfiliacaoServ: solicitarAfiliacao(candidatoId)
        AfiliacaoServ->>Afiliacao: criarAfiliacao()
        Afiliacao-->>AfiliacaoServ: afiliacaoCriada
        AfiliacaoServ-->>Controller: afiliacaoSolicitada
        
        alt É Pessoa Jurídica
            Controller-->>UI: solicitarCertidoes()
            UI-->>Voluntario: exibirTelaCertidoes()
            
            Voluntario->>UI: enviarCertidoes(certidoes, dadosRepresentante)
            UI->>Controller: processarCertidoesPJ(certidoes, dadosRepresentante)
            Controller->>Validacao: validarDocumentosPJ(certidoes, dadosRepresentante)
            Validacao-->>Controller: documentosValidos
            Controller->>Candidato: adicionarCertidoes(certidoes)
            Candidato-->>Controller: certidoesAdicionadas
        end
        
        Controller-->>UI: exibirFormularioPerfil()
        UI-->>Voluntario: apresentarFormularioPerfil()
    end

    Voluntario->>UI: preencherFormularioPerfil(habilidades, interesses)
    UI->>Controller: processarFormularioPerfil(dadosPerfil)
    Controller->>Validacao: validarDadosPerfil(dadosPerfil)
    Validacao-->>Controller: perfilValido
    Controller->>Perfil: adicionarHabilidades(habilidades)
    Perfil-->>Controller: habilidadesAdicionadas
    Controller->>Perfil: adicionarInteresses(interesses)
    Perfil-->>Controller: interessesAdicionados
    
    Controller->>TermoServ: obterTermoVigente()
    TermoServ->>Termo: obterTermoVigente()
    Termo-->>TermoServ: termoAtual
    TermoServ-->>Controller: termoCompromisso
    Controller-->>UI: exibirTermoCompromisso(termo)
    UI-->>Voluntario: apresentarTermoCompromisso(termo)

    alt Aceita termo
        Voluntario->>UI: aceitarTermo()
        UI->>Controller: processarAceiteTermo(true)
        Controller->>TermoServ: registrarAceite(candidatoId, true)
        TermoServ->>Termo: registrarAceite(now())
        Termo-->>TermoServ: aceiteRegistrado
        TermoServ-->>Controller: aceiteConfirmado
        
        Controller->>AfiliacaoServ: atualizarStatus(candidatoId, "AGUARDANDO_VALIDACAO")
        AfiliacaoServ->>Afiliacao: atualizarStatus("AGUARDANDO_VALIDACAO")
        Afiliacao-->>AfiliacaoServ: statusAtualizado
        AfiliacaoServ-->>Controller: statusConfirmado
        
        Controller->>EmailServ: enviarEmailValidacao(email)
        EmailServ->>EmailValid: gerarToken()
        EmailValid-->>EmailServ: token
        EmailServ-->>Controller: emailEnviado
        
        Controller-->>UI: solicitarValidacaoEmail()
        UI-->>Voluntario: exibirMensagemValidacaoEmail()

        Note over Voluntario, EmailServ: Validação de Email
        Voluntario->>EmailServ: validarEmail(token)
        EmailServ->>EmailValid: validarToken(token)
        EmailValid-->>EmailServ: tokenValido
        EmailServ->>AfiliacaoServ: atualizarStatus(candidatoId, "AGUARDANDO_APROVACAO")
        AfiliacaoServ->>Afiliacao: atualizarStatus("AGUARDANDO_APROVACAO")
        Afiliacao-->>AfiliacaoServ: statusAtualizado
        AfiliacaoServ-->>EmailServ: statusConfirmado
        EmailServ-->>Voluntario: exibirMensagemSucesso()

    else Rejeita termo
        Voluntario->>UI: rejeitarTermo()
        UI->>Controller: processarAceiteTermo(false)
        Controller->>TermoServ: registrarAceite(candidatoId, false)
        TermoServ->>Termo: registrarAceite(now())
        Termo-->>TermoServ: aceiteRegistrado
        TermoServ-->>Controller: aceiteConfirmado
        Controller->>AfiliacaoServ: atualizarStatus(candidatoId, "BLOQUEADO")
        AfiliacaoServ->>Afiliacao: atualizarStatus("BLOQUEADO")
        Afiliacao-->>AfiliacaoServ: statusAtualizado
        AfiliacaoServ-->>Controller: statusConfirmado
        Controller-->>UI: processoEncerrado()
        UI-->>Voluntario: exibirMensagemEncerramento()
    end
```

# ⚙️ UC003 - Aprova Afiliação

**Autor:** Ryan Ledo

#### diagrama de classes
```mermaid
classDiagram
    direction TB
    
    %% ========= CLASSES DE DOMÍNIO =========
    class Candidato {
        - Long id
        - String email
        - String cpfOuCnpj
        - String nome
        - String situacao
        - List~Certidao~ certidoes
        + obterDetalhesCompletos() Map~String, Object~
        + tornarVoluntario() Voluntario
    }

    class Afiliacao {
        - Long id
        - String status
        - LocalDateTime dataSolicitacao
        - LocalDateTime dataAprovacao
        - String motivoRejeicao
        + aprovar()
        + reprovar(motivo String)
        + obterStatus() String
    }

    class Perfil {
        - Long id
        - List~String~ habilidades
        - List~String~ interesses
        - String tipoPerfil
        + definirTipoPerfil(tipo String)
        + obterHabilidades() List~String~
        + obterInteresses() List~String~
    }

    class Voluntario {
        - Long id
        - String tipo
        + ativarConta()
    }

    class ContaAcesso {
        - Long id
        - String login
        - String senhaHash
        - LocalDateTime dataCriacao
        - Boolean ativo
        + gerarCredenciais() Boolean
        + ativar()
    }

    class Recomendacao {
        - Long id
        - LocalDateTime dataRecomendacao
        - Integer compatibilidade
        - List~ONG~ ongsRecomendadas
        - List~Campanha~ campanhasRecomendadas
        + calcularCompatibilidade(perfil Perfil, ong ONG) Integer
        + gerarRecomendacoes() List~Recomendacao~
    }

    class ONG {
        - Long id
        - String cnpj
        - String missao
        - String areaAtuacao
        - List~Campanha~ campanhas
        + obterCampanhasAtivas() List~Campanha~
    }

    class Campanha {
        - Long id
        - String titulo
        - String descricao
        - LocalDate dataInicio
        - LocalDate dataFim
        - String status
        + estaAtiva() Boolean
    }

    %% ========= CLASSES DE PROJETO =========
    class CandidatoRepository {
        <<Repository>>
        + buscarPorStatus(status String) List~Candidato~
        + obterPorId(id Long) Candidato
        + atualizar(candidato Candidato) Boolean
    }

    class AfiliacaoRepository {
        <<Repository>>
        + buscarPorCandidato(candidatoId Long) Afiliacao
        + atualizar(afiliacao Afiliacao) Boolean
    }

    class RecomendacaoService {
        <<Service>>
        + gerarRecomendacoes(perfil Perfil) List~Recomendacao~
        + buscarONGsCompativeis(perfil Perfil) List~ONG~
        + buscarCampanhasCompativeis(perfil Perfil) List~Campanha~
        + salvarRecomendacoes(recomendacoes List~Recomendacao~) Boolean
    }

    class ContaAcessoService {
        <<Service>>
        + gerarContaAcesso(candidato Candidato) ContaAcesso
        + enviarCredenciais(contaAcesso ContaAcesso, email String) Boolean
    }

    class NotificacaoService {
        <<Service>>
        + enviarEmailAprovacao(email String, recomendacoes List~Recomendacao~) Boolean
        + enviarEmailReprovacao(email String, motivo String) Boolean
        + enviarCredenciais(contaAcesso ContaAcesso, email String) Boolean
    }

    class AprovacaoController {
        <<Controller>>
        + listarCandidatosPendentes()
        + obterDetalhesCandidato(candidatoId Long)
        + aprovarCandidato(candidatoId Long)
        + reprovarCandidato(candidatoId Long, motivo String)
        + definirPerfilVoluntario(candidatoId Long, tipoPerfil String)
        + gerarRecomendacoes(candidatoId Long)
        + confirmarRecomendacoes(candidatoId Long, recomendacoes List~Recomendacao~)
    }

    class InterfaceSistema {
        <<Boundary>>
        + exibirListaCandidatos(candidatos List~Candidato~)
        + exibirDetalhesCandidato(candidato Candidato)
        + exibirPerfilVoluntario(perfil Perfil)
        + exibirRecomendacoes(recomendacoes List~Recomendacao~)
        + solicitarMotivoReprovacao()
        + exibirConfirmacaoAprovacao()
    }

    %% ========= RELACIONAMENTOS =========
    Candidato "1" -- "1" Afiliacao
    Candidato "1" -- "1" Perfil
    Candidato "1" -- "1" Voluntario
    Candidato "1" -- "1" ContaAcesso
    
    AprovacaoController --> CandidatoRepository
    AprovacaoController --> AfiliacaoRepository
    AprovacaoController --> RecomendacaoService
    AprovacaoController --> ContaAcessoService
    AprovacaoController --> NotificacaoService
    
    InterfaceSistema --> AprovacaoController
    
    RecomendacaoService --> ONG
    RecomendacaoService --> Campanha
    RecomendacaoService --> Recomendacao
```

#### diagrama de sequencia
```mermaid
sequenceDiagram
    participant Representante as Representante R+S
    participant UI as InterfaceSistema
    participant Controller as AprovacaoController
    participant CandidatoRepo as CandidatoRepository
    participant AfiliacaoRepo as AfiliacaoRepository
    participant RecomendacaoServ as RecomendacaoService
    participant ContaAcessoServ as ContaAcessoService
    participant NotificacaoServ as NotificacaoService
    participant Candidato as Candidato
    participant Afiliacao as Afiliacao
    participant Perfil as Perfil
    participant Voluntario as Voluntario
    participant ContaAcesso as ContaAcesso
    participant Recomendacao as Recomendacao
    participant ONG as ONG
    participant Campanha as Campanha

    Note over Representante, Campanha: Fluxo Principal - Aprovação de Afiliação

    Representante->>UI: acessarPainelAprovacao()
    UI->>Controller: listarCandidatosPendentes()
    Controller->>CandidatoRepo: buscarPorStatus("AGUARDANDO_APROVACAO")
    CandidatoRepo-->>Controller: listaCandidatos
    Controller-->>UI: retornarListaCandidatos(lista)
    UI-->>Representante: exibirListaCandidatos(lista)

    Representante->>UI: selecionarCandidato(candidatoId)
    UI->>Controller: obterDetalhesCandidato(candidatoId)
    Controller->>CandidatoRepo: obterPorId(candidatoId)
    CandidatoRepo-->>Controller: candidato
    Controller->>AfiliacaoRepo: buscarPorCandidato(candidatoId)
    AfiliacaoRepo-->>Controller: afiliacao
    Controller->>Perfil: obterDetalhesCompletos()
    Perfil-->>Controller: detalhesPerfil
    Controller-->>UI: retornarDetalhesCandidato(detalhes)
    UI-->>Representante: exibirDetalhesCandidato(detalhes)

    alt Aprova candidato
        Representante->>UI: aprovarCandidato()
        UI->>Controller: aprovarCandidato(candidatoId)
        Controller->>Afiliacao: aprovar()
        Afiliacao-->>Controller: aprovado
        
        Controller->>Candidato: tornarVoluntario()
        Candidato-->>Controller: voluntarioCriado
        
        Controller->>Perfil: obterHabilidades()
        Perfil-->>Controller: habilidades
        Controller->>Perfil: obterInteresses()
        Perfil-->>Controller: interesses
        Controller-->>UI: exibirPerfilVoluntario(perfil)
        UI-->>Representante: apresentarPerfilVoluntario(perfil)

        Representante->>UI: definirPerfilVoluntario(tipoPerfil)
        UI->>Controller: definirPerfilVoluntario(candidatoId, tipoPerfil)
        Controller->>Perfil: definirTipoPerfil(tipoPerfil)
        Perfil-->>Controller: tipoDefinido

        Representante->>UI: solicitarRecomendacaoONG()
        UI->>Controller: gerarRecomendacoes(candidatoId)
        Controller->>RecomendacaoServ: gerarRecomendacoes(perfil)
        RecomendacaoServ->>ONG: obterCampanhasAtivas()
        ONG-->>RecomendacaoServ: campanhas
        RecomendacaoServ->>Recomendacao: calcularCompatibilidade(perfil, ONG)
        Recomendacao-->>RecomendacaoServ: compatibilidade
        RecomendacaoServ-->>Controller: recomendacoesGeradas
        Controller-->>UI: retornarRecomendacoes(recomendacoes)
        UI-->>Representante: exibirRecomendacoes(recomendacoes)

        Representante->>UI: confirmarRecomendacoes(recomendacoes)
        UI->>Controller: confirmarRecomendacoes(candidatoId, recomendacoes)
        Controller->>RecomendacaoServ: salvarRecomendacoes(recomendacoes)
        RecomendacaoServ-->>Controller: recomendacoesSalvas

        Controller->>ContaAcessoServ: gerarContaAcesso(candidato)
        ContaAcessoServ->>ContaAcesso: gerarCredenciais()
        ContaAcesso-->>ContaAcessoServ: credenciaisGeradas
        ContaAcessoServ->>Voluntario: ativarConta()
        Voluntario-->>ContaAcessoServ: contaAtivada
        ContaAcessoServ-->>Controller: contaCriada

        Controller->>NotificacaoServ: enviarEmailAprovacao(email, recomendacoes)
        NotificacaoServ-->>Controller: notificacoesEnviadas
        Controller->>NotificacaoServ: enviarCredenciais(contaAcesso, email)
        NotificacaoServ-->>Controller: credenciaisEnviadas

        Controller-->>UI: confirmacaoAprovacaoSucesso()
        UI-->>Representante: exibirConfirmacaoAprovacao()

    else Reprova candidato
        Representante->>UI: reprovarCandidato()
        UI->>Controller: reprovarCandidato(candidatoId)
        UI-->>Representante: solicitarMotivoReprovacao()
        Representante->>UI: informarMotivoReprovacao(motivo)
        UI->>Controller: reprovarCandidato(candidatoId, motivo)
        Controller->>Afiliacao: reprovar(motivo)
        Afiliacao-->>Controller: reprovado
        Controller->>NotificacaoServ: enviarEmailReprovacao(email, motivo)
        NotificacaoServ-->>Controller: emailEnviado
        Controller-->>UI: confirmacaoReprovacaoSucesso()
        UI-->>Representante: exibirConfirmacaoReprovacao()
    end
```

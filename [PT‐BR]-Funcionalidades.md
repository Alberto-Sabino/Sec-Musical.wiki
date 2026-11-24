

[PT-BR]

**Projeto:** `sec-musical-mvp` · **Versão:** 1.0 · **Consolidação:** 4 de novembro de 2026

**Estado:** Todas as funcionalidades descritas abaixo estão entregues em produção.

> Catálogo consolidado dos requisitos funcionais (RF) e não funcionais (RNF) do produto. Descreve o comportamento final vigente; decisões intermediárias posteriormente substituídas não são tratadas como funcionalidades atuais. O estado informado pelo responsável prevalece sobre snapshots históricos divergentes.
>

## 1. Finalidade e atores

O Portal centraliza documentos oficiais e organiza solicitações entre encarregados e secretários musicais. Seus módulos de produto são **Biblioteca** e **Solicitações**, complementados por autenticação, perfil, navegação, auditoria, analytics e notificações.

- **Usuário/Encarregado:** consulta documentos disponíveis, cria solicitações e acompanha as próprias solicitações.
- **Administrador/Secretário:** administra arquivos e atende solicitações de acordo com suas permissões e setores. Pode ter mais de um setor, mas opera com um setor ativo por vez.
- As ações são controladas por **capabilities**. `cargo` identifica/exibe o perfil, mas não concede autorização por si só.

## 2. Requisitos funcionais

### RF-01 — Autenticação, sessão e contexto

- Login por e-mail e senha e encerramento de sessão.
- Carregamento do documento/contexto operacional após autenticação: estado da conta, capabilities e setores associados.
- Tratamento distinto para sessão carregando, sessão válida, usuário inativo, contexto inválido, falha de autenticação e sessão expirada, com feedback e navegação previsíveis.
- Guards para restringir rotas protegidas e incompatíveis com as permissões do usuário.
- Seletor de setor ativo para administradores com mais de um setor; as operações administrativas respeitam o setor selecionado.
- Primeiro acesso com troca de senha obrigatória: encaminhamento ao fluxo de alteração e bloqueio do uso operacional até sua conclusão.

### RF-02 — Senha e conta

- Fluxo público **Esqueci minha senha**, iniciado pelo login, com envio de e-mail de redefinição.
- Link de redefinição retorna à aplicação; código é validado e permite cadastrar nova senha.
- Usuário autenticado pode alterar a própria senha mediante reautenticação.
- Tela **Minhas informações** exibe os dados cadastrais e o contexto pertinente e reúne as ações de alterar senha e sair.
- Mensagens de recuperação não confirmam se determinado e-mail está cadastrado; erros não expõem detalhes internos e senhas nunca aparecem em texto simples.

### RF-03 — Home e navegação

- Home autenticada apresenta contexto do usuário, setor ativo quando aplicável e acesso aos módulos Biblioteca e Solicitações.
- Barra inferior persistente na área autenticada, ausente no login, permite navegar diretamente entre módulos e destaca o módulo ativo. A barra é de navegação, não de ações de criação.
- A navegação entre módulos não exige passar pela Home.
- `← Voltar` aparece em telas internas e usa o histórico real de navegação.
- Ao sair de formulário com alterações não salvas, o sistema pede confirmação; sem alterações pendentes não bloqueia a navegação.
- Acesso ao perfil por ação/ícone de conta na área autenticada.

### RF-04 — Biblioteca: consulta e download

- Listagem e descoberta de arquivos por tipo/categoria, com apresentação do tipo por ícone.
- Busca por nome, resultados e detalhe do arquivo com metadados pertinentes.
- Download autenticado dos formatos suportados pela Biblioteca, incluindo PDF e XLSX.
- Compatibilidade com arquivos legados sem metadado de extensão, inferindo-a do nome quando aplicável.
- Indicação visual de arquivos globais e privados; consulta depende de visibilidade, setor e permissões do usuário.
- Estados de carregamento, erro e resultado vazio preservam o contexto e apresentam feedback claro.

### RF-05 — Biblioteca: administração

- Usuário autorizado pode cadastrar arquivo com metadados, editar dados, substituir o binário e remover arquivo.
- Confirmação de remoção identifica o arquivo afetado.
- Escopo de arquivo pode ser global ou restrito a setor; somente usuários com permissão correspondente administram arquivos do respectivo escopo.
- Upload valida formato, extensão, MIME, tamanho e estrutura/categoria permitidos; a validação não depende apenas do navegador.
- Operações de arquivo usam Cloud Storage real em produção e Storage Emulator em desenvolvimento, preservando o mesmo contrato.
- Operações administrativas relevantes geram auditoria básica.

### RF-06 — Solicitações: usuário/Encarregado

- Criar solicitação com tipo, campos e contexto de setor definidos pelo produto.
- Listar as próprias solicitações, abrir detalhe e consultar status, datas, informações e histórico.
- Editar ou cancelar enquanto a solicitação estiver aberta.
- Consultar a resposta e baixar o arquivo final quando concluída e disponível.
- O fluxo atual não permite anexar arquivo na abertura pelo usuário.
- Depois de download bem-sucedido do anexo final, registrar a visualização para auditoria.

### RF-07 — Solicitações: administrador/Secretário

- Fila de solicitações do setor ativo, com acesso aos detalhes e histórico.
- Assumir solicitação aberta por operação transacional; registrar o responsável e evitar assunção concorrente.
- O responsável atribuído executa as ações administrativas previstas no fluxo.
- Registrar comentário público visível ao solicitante; não existe canal separado de comentário interno.
- Anexar uma resposta final em PDF de até 2 MB; concluir ou cancelar conforme as transições válidas.
- Registrar as ações e mudanças relevantes no histórico/auditoria. A visualização do anexo é registrada somente após download concluído pelo solicitante.
- O fluxo prevê um único anexo final por solicitação.

### RF-08 — Listagens de Solicitações

- Listagens do usuário e do administrador oferecem filtros sempre visíveis por status e tipo.
- Status permitem multisseleção e iniciam com **Em aberto** e **Em andamento** selecionados; tipo é uma seleção opcional única.
- Aplicar conjuntamente os filtros escolhidos e ordenar da solicitação mais recente para a mais antiga.
- Paginação de 15 itens calculada sobre a lista filtrada; aparece apenas acima de 15 resultados e informa totais de itens/páginas, com navegação próxima, anterior e por página.
- Alterar filtro retorna à primeira página; a paginação não aponta para página inexistente.
- Estado vazio mostra ilustração SVG e texto claro sem remover filtros ou contexto.
- Tipo de solicitação é reconhecível por ícone nas listas e nos detalhes.

### RF-09 — Modelo final de acesso e visibilidade

- Permissões são expressas por capabilities para leitura/gestão da Biblioteca, criação/consulta/atuação em Solicitações e ações autorizadas sobre usuários.
- Firestore usa capabilities do usuário; Storage usa claims sincronizadas. Capability ausente não autoriza.
- Arquivos da Biblioteca distinguem visibilidade pública/privada e escopo global/setor.
- O modelo final usa `arquivo_privado` e capabilities/claims. Os mecanismos intermediários `nivel_acesso` e `admin_global` foram removidos; não são requisitos nem regras vigentes.
- O projeto possui mecanismo server-side autorizado para sincronizar claims derivadas do cadastro do usuário.

### RF-10 — Notificações Web Push

- Usuário pode ativar notificações push, sujeito à permissão do navegador.
- Registrar e manter Firebase Installation IDs (FIDs) associados à conta, com ciclo de vida e revogação/desregistro.
- Cloud Functions enviam notificações server-side a administradores ativos elegíveis quando ocorrem eventos pertinentes de criação/atualização de solicitação.
- Tratar mensagens em primeiro e segundo plano e permitir que a interação leve ao destino da solicitação.
- Tratar FIDs inválidos, falhas e novas tentativas; tags do cliente reduzem duplicação visual, sem garantia de entrega exatamente uma vez.

**Compatibilidade:** Spec 25 publicada e validada em desktop e Android. No iPhone, Web Push requer PWA instalado na tela de início. Validado também no iOS com sucesso (fluxo PWA)

### RF-11 — Auditoria, analytics e publicação

- Registrar eventos de auditoria pertinentes à administração da Biblioteca, ao ciclo das Solicitações e à visualização do anexo final.
- Instrumentar uso por Google Analytics 4, incluindo acessos a telas e interações de navegação e dos módulos, conforme o plano de eventos do projeto.
- Publicar a SPA no Firebase Hosting, com Authentication, Firestore, Storage e Functions de produção integrados.
- Oferecer ambiente de desenvolvimento com emuladores Firebase; a seleção do modo local/produção é central e não exige bifurcar telas ou contratos.

## 3. Requisitos não funcionais

### RNF-01 — Segurança e privacidade

- Negação por padrão e autorização aplicada nos serviços Firebase; guards e controles visuais são complementares, não fronteira de segurança.
- Restringir dados e arquivos por identidade, estado ativo, capability, setor e visibilidade.
- Validar dados e uploads na infraestrutura; proteger operações contra alteração de campos, caminhos ou estados fora do contrato.
- Proteger credenciais e dados pessoais; não expor senhas ou detalhes internos em respostas de erro.
- Não tratar cargo exibido como permissão nem URL pública como controle de acesso.

### RNF-02 — Integridade e rastreabilidade

- Manter contratos e caminhos de dados consistentes entre emulador e produção.
- Usar transações em operações concorrentes críticas e bloquear transições inválidas.
- Registrar autoria e referência nos eventos de auditoria; proteger os registros contra alteração indevida pelo cliente.
- Sincronizar claims com o cadastro e remover identificadores FCM inválidos.

### RNF-03 — Usabilidade, responsividade e acessibilidade

- Abordagem mobile-first, responsiva e legível em telas pequenas.
- Formulários diretos, textos concisos, ações principais previsíveis e estados visuais consistentes.
- Diferenciar ações destrutivas e identificar o objeto nas confirmações.
- Usar foco visível, modais acessíveis e sinais além de cor para comunicar estados.
- Respeitar preferência de movimento reduzido; animações devem ser sutis e não interromper tarefas.

### RNF-04 — Desempenho e estabilidade visual

- Manter dependências e interface enxutas, evitando bibliotecas extensas sem necessidade.
- Usar motion sem instabilidade visual ou deslocamento de layout desnecessário.
- Apresentar carregamento sem mostrar conteúdo vazio enganoso enquanto os dados são obtidos.
- Configurar cache para equilibrar assets versionados com atualização do HTML e do Service Worker.

### RNF-05 — Compatibilidade e disponibilidade

- Operar como SPA em navegadores desktop e dispositivos móveis compatíveis com os serviços usados.
- Para Web Push em iOS, exigir instalação do PWA na tela de início.
- O PWA não oferece modo offline completo nem precache geral.
- Operações de arquivos são reais nos dois modos: Storage Emulator local e Cloud Storage em produção.

### RNF-06 — Qualidade e testabilidade

- Testar lógica pura com testes unitários e autorização com cenários permitidos e negados nos emuladores.
- Executar testes de Rules em ambiente Docker reproduzível, além de builds e análise estática.
- Regressão registrada em 3/11/2026: 208 testes unitários e 162 testes de Rules aprovados; ESLint e builds aprovados.
- Esses números são casos de teste, não percentual de cobertura. Não há relatório percentual de linhas/branches nem suíte E2E de navegador declarada.

### RNF-07 — Manutenibilidade e evolução controlada

- Separar interface, casos de uso, repositórios e infraestrutura; centralizar contratos compartilhados.
- Documentar decisões e atualizar o estado do projeto junto às implementações.
- Desenvolver em lotes/specs revisáveis, sem expansão não aprovada de escopo; mudanças de segurança e contratos exigem revisão humana.
- Usar mapas do grafo como navegação do contexto, não como substituto do código ou das fontes de decisão.

## 4. Rastreabilidade das Specs 00–25

| Spec | Entrega consolidada no catálogo |
| --- | --- |
| **00 — Estrutura do kit** | Mapa da estrutura do repositório e dos blocos de contexto; base de navegação documental, sem funcionalidade de tela independente. |
| **01 — Fundação técnica** | Aplicação Vue/Firebase, ambientes, estrutura, emuladores e base de segurança versionada. |
| **02 — Autenticação e contexto** | Login, logout, sessão, contexto do usuário, setor ativo e guards. |
| **03 — Design system** | Tokens, componentes reutilizáveis, layout mobile-first e estados visuais comuns. |
| **04 — Biblioteca: consulta** | Consulta, filtros iniciais, detalhe e download autenticado. |
| **05 — Biblioteca: administração** | Cadastro, edição, substituição, remoção e auditoria básica de arquivos. |
| **06 — Solicitações do usuário** | Criação, consulta, edição/cancelamento em aberto e download da resposta. |
| **07 — Solicitações administrativas** | Fila, assunção transacional, comentário público, anexo final e conclusão/cancelamento. |
| **08 — Segurança e testes críticos** | Proteção de dados/arquivos, auditoria, transições válidas e testes de autorização. |
| **09 — Execução da Sprint 1** | Entrega operacional da fundação, autenticação, design system e Biblioteca ponta a ponta. |
| **10 — Execução da Sprint 2** | Entrega ponta a ponta das Solicitações, validação de segurança e publicação piloto. |
| **11 — Infraestrutura local** | Seleção central entre emulador e produção; Storage real via SDK nos dois modos; remoção do mock. |
| **12 — Tipos e cadastro** | Ajustes de tipos e inclusão/uso de `comum_congregacao` no contexto e dados definidos. |
| **13 — Shell e orientação** | Home, contexto, seletor de setor, barra inferior, módulo ativo, retorno e proteção de formulário. |
| **14 — Biblioteca: descoberta** | Busca por nome, navegação por tipo, metadados, compatibilidade legada e upload centralmente validado. |
| **15 — Solicitações: listagens** | Filtros, ordenação, paginação, identificação por ícone, linearidade de detalhes e estado vazio. |
| **16 — Senha e perfil** | Recuperar/redefinir/alterar senha e reunir dados e ações da conta em Minhas informações. |
| **17 — Claims e hardening** | Sincronização autorizada de claims e reforço de autorização Firestore/Storage. |
| **18 — Biblioteca Global** | Escopo global/setor e governança correspondente, consolidada no modelo final por capabilities. |
| **19 — UI Motion** | Animações leves e padronizadas, com atenção à estabilidade visual e movimento reduzido. |
| **20 — Primeiro acesso** | Troca obrigatória de senha antes do acesso operacional quando marcada como pendente. |
| **21 — Auditoria do anexo** | Evento de anexo visualizado somente após download bem-sucedido pelo solicitante. |
| **22 — Capabilities e claims** | Modelo de permissões por capabilities e espelhamento de claims para Storage. |
| **23 — Hard cut de autorização** | Remoção de mecanismos legados; modelo final por capabilities/claims, `cargo` informativo e `arquivo_privado`. |
| **24 — Hardening de Storage** | Validações adicionais de caminho/extensão/nível, testes anti-bypass e consistência dos seeds. |
| **25 — FCM Web** | Registro por FID e notificações server-side para eventos de Solicitações, em primeiro e segundo plano. |

## 5. Limites explícitos do escopo entregue

Para não interpretar itens históricos ou desejos futuros como funcionalidades atuais, o MVP não inclui: interface completa de gestão de usuários; múltiplos anexos por solicitação; comentários internos separados dos públicos; workflow avançado de aprovação; geração automática de fichas; backend tradicional; nem experiência offline completa.

## 6. Referências de consolidação

Conteúdo consolidado a partir do kit de contexto do repositório, Specs 01–25, Steering, documento técnico mestre, documentação de módulos, testes e registro de execução. A rastreabilidade acima agrupa as Specs por entrega e evita duplicar a mesma funcionalidade quando uma spec posterior aprimora ou substitui sua implementação.
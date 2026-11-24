[EN]
## Product overview

The Secretaria Musical Portal brings together official music ministry documents and requests submitted by music coordinators in one place.

The project was created to organize work that can otherwise be scattered across conversations, private messages, and files shared through different channels.

The goal is simple: make information easier to find and give each request a clear path from submission to the secretary’s response.

## The workflow we want to improve

When documents circulate through multiple channels, finding the correct version becomes more difficult. Recurring questions also reach the secretariat individually, while requests sent by message may lack a clear record of who is responsible, their status, or the response provided.

The portal brings both sides of this workflow together: access to materials and request handling. The goal is to reduce scattered searches and help everyone keep track of what they need to do.

## What the portal offers

### Official materials library

Coordinators can access documents available globally or within their sector, browse by content type, search by name, and download files. The secretariat can add, update, and remove materials, controlling their visibility according to assigned permissions.

Global files can be managed by users with the specific permission to do so. Other secretaries can manage materials for the sectors they have access to. Materials can be public or private; access is determined by the permissions system, not solely by the role displayed on a user’s profile.

### Trackable requests

A coordinator can submit a request and track its progress directly in the portal. While the request is open, they can edit or cancel it. The secretariat can take ownership of the request, record a response, and attach a final PDF if needed. Once the request is completed, the response and any attached file remain associated with it. The requester can view the history and download the final attachment; access to that file is restricted to the requester.

### Secretariat work queue

Secretaries with permission to handle requests can view the queues for the sectors they have access to and work with one active sector at a time. They can filter the queue, take ownership of requests, and record the person responsible, status, and response, maintaining a shared reference for each request’s progress.

### Notifications

The portal also provides push notifications for selected request events. Notifications are sent by Firebase server-side services. Tapping a notification takes the user to the corresponding request, subject to their permissions and sector access. Availability depends on browser or device support and settings.

## An experience designed for everyday use

The interface is mobile-first, with direct access to the Library and Requests. Screens feature clear primary actions, concise messages, and confirmations before destructive operations. The system also helps prevent accidental loss of form changes.

Coordinators submit requests for the sector they belong to. Secretaries may have access to more than one sector, but select one active sector to work with in the interface. This keeps each query and work queue in the appropriate context.

## A carefully prepared foundation

The portal is deployed and operates in production on Google infrastructure. The solution includes authentication, a database, actual file storage, access rules, hosting, Analytics with usage reports, and push notifications.

Authorization is enforced through Firebase Security Rules and the system’s permissions model, in addition to interface controls. The implementation separates screens, business workflows, and infrastructure access, making maintenance easier without introducing unnecessary complexity.

Automated tests and a local emulator environment are also available to validate changes without experimenting directly with production data.

## Current status

The features documented in Specs 01–25 have been built and are in production, including the Library, Requests, access controls, attachment-view auditing, and FCM notifications.

The pilot and its scale are operational stages separate from product implementation. This document does not specify the number of sectors or participants, nor does it claim pilot results; those details should be updated once operationally confirmed.

## What the pilot will help answer

- Can coordinators find materials more independently?
- Are requests easier to track for both requesters and the people handling them?
- Does the secretariat have greater clarity about who is responsible and what happens next?
- Do notifications help users keep track of relevant events?

These outcomes will be evaluated as the portal is used. Its purpose is to better organize the work; its actual effect on daily routines should be confirmed through indicators and participants’ experiences.

---

[PT-BR]

## Apresentação do produto

O Portal Secretaria Musical reúne em um único lugar os documentos oficiais da área musical e as solicitações feitas pelos encarregados.

O projeto foi criado para organizar um trabalho que pode ficar espalhado entre conversas, mensagens privadas e arquivos compartilhados por diferentes canais.

A proposta é simples: facilitar a consulta de informações e oferecer às solicitações um caminho claro, da abertura à resposta da secretaria.

## A rotina que queremos melhorar

Quando documentos circulam por vários canais, fica mais difícil encontrar a versão correta. Dúvidas recorrentes também chegam individualmente à secretaria, enquanto pedidos enviados por mensagem podem ficar sem um histórico claro de responsável, situação ou devolutiva.

O portal reúne esses dois lados da rotina: a consulta de materiais e o atendimento de solicitações. O objetivo é reduzir a procura dispersa e permitir que cada pessoa acompanhe o que precisa fazer.

## O que o portal oferece

### Biblioteca de materiais oficiais

Os encarregados podem consultar documentos disponíveis globalmente ou para seu setor, navegar por tipos de conteúdo, buscar pelo nome e baixar arquivos. A secretaria pode cadastrar, atualizar e remover materiais, controlando a visibilidade conforme as permissões atribuídas.

Arquivos globais podem ser gerenciados por usuários com a permissão específica para essa função. Outros secretários podem gerenciar materiais dos setores para os quais têm acesso. A visibilidade pode ser pública ou privada; permissões são determinadas pelo sistema de acesso, não apenas pelo cargo exibido no perfil.

### Solicitações acompanháveis

O encarregado abre uma solicitação e acompanha seu andamento no próprio portal. Enquanto está em aberto, pode editá-la ou cancelá-la. A secretaria pode assumir o atendimento, registrar a resposta e, se necessário, anexar um PDF final. Quando a solicitação é concluída, a resposta e o arquivo, se houver, ficam associados ao pedido. O solicitante pode acompanhar o histórico e baixar o anexo final; o acesso ao arquivo é restrito ao próprio solicitante.

### Fila de trabalho da secretaria

Secretários com permissão para atuar em solicitações consultam a fila dos setores aos quais têm acesso e operam com um setor ativo por vez. Podem filtrar a fila, assumir solicitações e registrar responsável, situação e devolutiva, mantendo uma referência comum sobre o andamento do pedido.

### Notificações

O portal também oferece notificações push para eventos selecionados de solicitações. O envio é feito por serviços server-side do Firebase, e tocar na notificação leva à solicitação correspondente, respeitando as permissões e os setores do usuário. A disponibilidade depende do suporte e das configurações do navegador ou dispositivo.

## Uma experiência pensada para o uso diário

A interface prioriza o celular, com acesso direto à Biblioteca e às Solicitações. As telas usam ações principais claras, mensagens objetivas e confirmações antes de operações destrutivas. O sistema também ajuda a evitar a perda acidental de alterações em formulários.

O encarregado abre solicitações para o setor ao qual pertence. Secretários podem ter acesso a mais de um setor, mas selecionam um setor ativo para operar na interface. Essa organização mantém cada consulta e cada fila no contexto correto.

## Uma base preparada com cuidado

O portal está publicado e opera em produção na infraestrutura do Google. A solução inclui autenticação, banco de dados, armazenamento real de arquivos, regras de acesso, hospedagem, Analytics com relatórios de uso e notificações push.

A autorização é aplicada pelas regras do Firebase e pelo modelo de permissões do sistema, além dos controles da interface. A implementação separa telas, fluxos de negócio e acesso à infraestrutura, facilitando manutenção sem introduzir complexidade desnecessária.

Também há testes automatizados e um ambiente local com emuladores para validar mudanças sem experimentar diretamente com os dados de produção.

## Situação atual

As funcionalidades documentadas nas Specs 01–25 foram construídas e estão em produção, incluindo a Biblioteca, as Solicitações, os controles de acesso, a auditoria de visualização de anexos e as notificações FCM.

O piloto e sua escala são etapas operacionais distintas da implementação do produto. Este material não fixa números de setores ou participantes nem declara resultados do piloto; esses dados devem ser atualizados quando houver confirmação operacional.

## O que o piloto vai ajudar a responder

- Os encarregados conseguem encontrar materiais com mais autonomia?
- As solicitações ficam mais fáceis de acompanhar para quem pede e para quem atende?
- A secretaria ganha mais clareza sobre responsáveis e próximos passos?
- As notificações ajudam os usuários a acompanhar os eventos relevantes?

Esses são resultados a avaliar com o uso. A proposta do portal é organizar melhor o trabalho; seu efeito real na rotina deve ser confirmado por indicadores e pela experiência dos participantes.

---
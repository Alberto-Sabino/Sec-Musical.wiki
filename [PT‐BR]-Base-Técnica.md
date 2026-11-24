[PT-BR]

**Projeto:** `sec-musical-mvp`

**Data de referência:** 4 de novembro de 2026

**Escopo:** arquitetura de software, stack, dependências, práticas de engenharia, testes e infraestrutura. Este relatório descreve a base técnica; não é um guia de onboarding nem uma especificação funcional. Não detalha regras de negócio, regras individuais do Firebase, índices ou arquivos específicos.

## 1. Síntese executiva

O Portal Musical é uma aplicação web SPA, mobile-first, construída com Vue e Firebase. A arquitetura é predominantemente client-side e serverless: o frontend conversa diretamente com os serviços gerenciados do Firebase; Cloud Functions ficam reservadas a operações que exigem execução privilegiada ou processamento server-side.

O código adota separação pragmática de responsabilidades por camadas e módulos funcionais. Não implementa uma arquitetura formal de Clean Architecture ou Domain-Driven Design; usa convenções de camadas e padrões conhecidos na medida em que resolvem necessidades concretas, sem abstrações genéricas por antecipação.

Conforme confirmação do responsável em 4 de novembro de 2026, as Specs 01–25 estão construídas e em produção. A Spec 25, de notificações Web Push, foi publicada e validada em desktop e Android em 3 de novembro de 2026. A validação em iPhone segue pendente, pois requer o PWA instalado na tela de início do iOS.

## 2. Stack e dependências

### Aplicação e interface

| Tecnologia ou dependência | Versão declarada | Papel arquitetural |
| --- | --- | --- |
| Vue | `^3.5.13` | Camada de interface reativa; componentes Single-File e Composition API. |
| Vue Router | `^4.5.0` | Navegação da SPA, guards e metadados de rota. |
| Firebase JavaScript SDK | `^13.1.0` | Integração modular do cliente com Authentication, Firestore, Storage, Analytics e Messaging. |
| Vite | `^6.0.7` | Servidor de desenvolvimento e ferramenta de build. |

### Backend gerenciado e runtime

| Tecnologia ou dependência | Versão declarada | Papel arquitetural |
| --- | --- | --- |
| Node.js | `22.23.3` | Runtime de desenvolvimento, Functions e imagens Docker do projeto. |
| `firebase-admin` | `14.5.0` | Acesso privilegiado a serviços Firebase nas Functions. |
| `firebase-functions` | `7.4.0` | Definição de callable Functions e triggers. |

### Desenvolvimento, qualidade e testes

| Tecnologia ou dependência | Versão declarada | Papel arquitetural |
| --- | --- | --- |
| Firebase CLI | `13.29.1` | Emuladores, execução local e operações de projeto/deploy. |
| `@firebase/rules-unit-testing` | `^6.0.0` | Testes automatizados de autorização nos emuladores. |
| ESLint | `9.17.0` | Análise estática e aplicação de convenções de código. |
| `eslint-plugin-vue` | `9.32.0` | Regras de análise para componentes e código Vue. |
| Prettier | `3.4.2` | Formatação consistente. |
| `node:test` e `node:assert` | Nativos do Node.js | Execução e asserção dos testes unitários, sem framework adicional. |
| Docker e Docker Compose | — | Isolamento e reprodução do ambiente Firebase Emulator e dos testes de Rules. |

Versões com `^` representam intervalos semver declarados; o lockfile fixa as versões efetivamente resolvidas. Os manifests do repositório são a referência para atualização futura de versões.

### Dependências deliberadamente não adotadas

- **Pinia/Vuex:** não há store externo. Estado de sessão e estado compartilhado são tratados com Vue e composables, sem introduzir outra camada global de estado.
- **Axios ou cliente HTTP genérico:** a integração principal usa os SDKs Firebase; o projeto não mantém uma API REST própria.
- **Biblioteca de componentes de UI:** a interface utiliza componentes e tokens próprios para manter uma base visual pequena e controlada.
- **Pacote completo de ícones:** são usados recursos SVG locais; evita-se carregar uma biblioteca extensa para necessidades pontuais.
- **Jest/Vitest:** testes unitários usam o runner nativo do Node. Para Rules, usa-se a biblioteca oficial de testes Firebase.
- **Express, ORM ou banco relacional:** não há servidor tradicional nem camada SQL; o backend operacional é composto por serviços Firebase e Functions pontuais.
- **Framework E2E de navegador:** não consta como dependência da base consultada; a validação de interface inclui navegação e smoke tests manuais.

A baixa quantidade de dependências reduz custo de atualização e superfície de manutenção. A contrapartida é a ausência de algumas capacidades prontas — como suíte E2E ou componentes visuais de terceiros — que não são necessárias para a arquitetura atual, mas devem ser reconsideradas caso o escopo cresça.

## 3. Arquitetura e camadas

O fluxo de dependências segue, em termos gerais:

```
Interface e navegação
↓
Composables e casos de uso
↓
Repositórios e adaptadores de infraestrutura
↓
Firebase SDK e serviços gerenciados

Cloud Functions: operações server-side específicas
```

### Camadas e responsabilidades

- **Apresentação:** páginas, componentes Vue, formulários, estados visuais, feedback e navegação. A interface não deve concentrar consultas Firebase nem ser a fonte de autorização.
- **Composables:** estado e comportamento reutilizáveis entre componentes, sobretudo sessão e navegação.
- **Aplicação/casos de uso:** coordenação dos fluxos, validações de aplicação e composição de operações. Mantém a interface desacoplada dos detalhes de persistência.
- **Acesso a dados:** repositórios encapsulam consultas e gravações do Firestore.
- **Infraestrutura de arquivos:** adaptador concentra operações de Storage. A seleção entre emulador e produção é centralizada; não se espalha por telas e casos de uso.
- **Serviços Firebase:** inicialização e configuração dos SDKs e dos ambientes.
- **Cloud Functions:** pacote ESM independente do frontend. Não importa módulos de `src/`; contratos compartilhados relevantes são mantidos de forma explícita e verificados por testes.

A separação é arquitetural e convencional, não uma imposição de framework. O objetivo é manter as dependências orientadas para dentro do fluxo de aplicação e evitar que a camada visual conheça detalhes do Firebase.

## 4. Padrões e conceitos de engenharia

### Padrões identificáveis na base

- **Repository pattern:** centraliza acesso a dados e reduz consultas diretamente nas telas.
- **Use Case / Application Service:** representa operações da aplicação e coordena interface, repositórios e infraestrutura.
- **Adapter:** isola a integração de arquivos com Cloud Storage e uniformiza o contrato usado pela aplicação.
- **Composables:** reutilizam estado e lógica de interface segundo o modelo de composição do Vue.
- **Feature-oriented modularity:** organiza funcionalidades por módulos, preservando componentes e serviços compartilháveis fora deles.
- **Single source of truth:** tipos, estados, capacidades, configuração de ambiente e parâmetros transversais são centralizados para reduzir duplicação e inconsistência.
- **Configuration by environment:** um seletor de modo determina o uso de emuladores ou produção; a lógica de domínio não é bifurcada por ambiente.
- **Defense in depth:** guards e controles de UI apoiam a experiência, enquanto a autorização efetiva é aplicada na infraestrutura Firebase. A interface não é tratada como fronteira de segurança.
- **Fail closed / deny by default:** a postura de segurança privilegia negação por padrão e liberação explícita, testada nos emuladores.

Esses padrões não significam que o projeto adote integralmente Clean Architecture, DDD, CQRS ou microserviços. Não há evidência de agregados e bounded contexts formais, barramento de comandos/eventos de aplicação, nem decomposição de backend em serviços independentes. O desenho é uma arquitetura modular em camadas, adequada ao escopo atual.

### Práticas de código

- Preferência por código legível e estrutura explícita em vez de comentários que compensem código confuso.
- Regras e valores transversais mantidos em fontes únicas, evitando enums, limites ou mapeamentos paralelos.
- ESLint aplica convenções mecânicas, incluindo chaves em condicionais e loops.
- Prettier padroniza a formatação; o comando de verificação e os comandos que modificam arquivos são separados conceitualmente.
- Componentes são reutilizados quando há padrão real compartilhado; evita-se criar abstrações genéricas sem uso concreto.
- Mudanças de segurança, contratos e arquitetura passam por revisão humana, conforme a governança técnica do projeto.

## 5. Firebase e infraestrutura

O Firebase é parte central da arquitetura, não apenas uma camada de persistência:

- **Authentication:** identidade e sessão de usuários.
- **Cloud Firestore:** persistência documental e consultas da aplicação.
- **Cloud Storage:** arquivos, acessados por uma abstração de infraestrutura.
- **Firebase Security Rules:** enforcement de acesso no backend gerenciado; a UI é defesa em profundidade, não substituto das Rules.
- **Firebase Hosting:** publicação da SPA, roteamento de fallback, cache e headers de segurança configurados.
- **Cloud Functions:** operações privilegiadas e triggers que não devem ser executados como lógica confiável no cliente.
- **Firebase Cloud Messaging Web:** notificações push com registro de instalações e processamento server-side.
- **Firebase Emulator Suite:** ambiente local integrado para Auth, Firestore, Storage e Functions.
- **GA4 e PWA:** analytics de uso, manifest e Service Worker para notificações. O PWA não implementa precache/offline completo.

O projeto usa o mesmo contrato de aplicação em desenvolvimento e produção, alternando centralmente entre emuladores e serviços reais. O ambiente local é executado em Docker, com persistência/exportação de dados dos emuladores. Produção usa o plano Blaze; Storage e Functions estão publicados.

O tratamento de notificações combina lógica de processamento separada dos adaptadores do Firebase Admin SDK. Há limites e tratamento de falhas/retries; não há garantia de entrega exatamente uma vez. Os triggers FCM não puderam ser exercitados integralmente no emulador utilizado, então esse fluxo foi validado por smoke tests em produção.

## 6. Testes e evidências de qualidade

### Estratégia de testes

- **Testes unitários:** `node:test` e `node:assert`, com foco em lógica pura, helpers, mapeamentos, processamento de notificações e comportamento do Service Worker. Onde possível, são executados sem rede e sem dependência do Firebase.
- **Testes de Rules:** `@firebase/rules-unit-testing` contra Firestore e Storage Emulator, cobrindo operações permitidas e negadas com identidades simuladas.
- **Build e análise estática:** builds de desenvolvimento/produção e ESLint compõem a regressão técnica.
- **Validação manual e smoke tests:** complementam os testes automatizados em fluxos de UI e recursos cuja infraestrutura não é reproduzida integralmente localmente.

O registro de regressão mais recente consultado, de 3 de novembro de 2026, informa **208 testes unitários aprovados** e **162 testes de Rules aprovados**, além de ESLint e builds aprovados. Os números são casos de teste, não porcentagem de cobertura.

### Limites da cobertura comprovada

- Não há relatório configurado de cobertura percentual de linhas ou branches.
- Não há framework automatizado E2E de navegador identificado nas dependências consultadas.
- A validação de triggers FCM depende de smoke tests em produção devido à limitação documentada do emulador.
- Web Push foi validado em desktop e Android; validação no iPhone permanece pendente.

Esses limites são explicitados para não converter aprovação de testes existentes em afirmações não comprovadas de cobertura total.

## 7. Metodologia de desenvolvimento e governança

O desenvolvimento é **spec-driven** e **documentação-first**. As Specs descrevem escopo, decisões técnicas, critérios de aceite e validações; os Steering documents estabelecem guardrails permanentes de arquitetura, UX, segurança e processo.

A execução é incremental, em lotes pequenos e revisáveis. Mudanças devem permanecer no escopo da spec ativa; decisões estruturais, dependências novas, contratos e segurança exigem validação humana. A documentação de estado é atualizada junto às implementações para reduzir divergência entre código, decisões e produção.

Kiro é utilizado como acelerador de implementação, não como autoridade autônoma sobre arquitetura ou produto. Antes de mudar código, o processo pede identificar a spec e as fontes pertinentes, conferir o que já existe, propor a solução mais simples e validar o resultado. Mapas Graphify/Repomix são recursos de navegação e contexto; não substituem o código nem as fontes de decisão do projeto.

Há automação local por scripts e Docker, mas o material consultado não comprova a existência de um runner externo de CI. Portanto, este relatório não afirma que haja pipeline de CI configurado.

## 8. Restrições técnicas e pontos de atenção registrados

- **Compatibilidade de runtime:** foi registrado um aviso de `engines`: `@firebase/app` 0.16.x declara Node `>=24.12`, enquanto o runtime adotado e validado é Node `22.23.3`. A decisão documentada foi manter Node 22 naquele momento, sem override ou migração imediata.
- **Auditoria de dependências:** a auditoria registrada em 30 de outubro de 2026 apontou quatro achados de severidade alta em uma dependência transitiva `@grpc/grpc-js` 1.9.16 na árvore do frontend. O registro considera que o código Node afetado não é incluído no bundle do navegador; a árvore de Functions não apontou vulnerabilidades naquela auditoria. A auditoria não foi refeita para esta revisão, portanto esses dados são um registro datado, não uma avaliação atualizada de vulnerabilidades.
- **Entrega FCM:** não há deduplicação durável que assegure exatamente uma entrega por evento; o cliente reduz duplicatas por mecanismo de apresentação. É uma característica de confiabilidade, não uma garantia de entrega única.

## 9. Base documental

Este relatório foi consolidado a partir dos manifests de dependências, documentação de contribuição e arquitetura, guias de setup e testes, Specs 01–25, Steering documents, registro de execução e mapas de relações do projeto. Em caso de mudança futura, versões e estado de publicação devem ser conferidos nos manifests e no registro vivo de execução; regras funcionais detalhadas permanecem nas respectivas Specs e não fazem parte deste relatório.
# Testes Caixa Cinza em API de Autenticação – Supabase + Postman

> **Aluno:** Vinicius Rocha – RA 252229
> **Disciplina:** UX/UI e Testes de Software – Prof. Daniel Ohata
> **Data de execução:** 03/12/2026

## Estrutura do repositório

```
/README.md                → documentação completa da atividade
/postman/                 → coleção e environment exportados do Postman
/prints/                  → evidências (capturas de tela) feitas durante a atividade
/planilha/                → planilha de registro dos testes
```

---

# Introdução

As APIs de autenticação são a porta de entrada de quase todo sistema: se o login aceita quem não deveria, ou rejeita quem deveria entrar, todo o resto fica comprometido. Nesta atividade foi montado um ambiente de autenticação real no **Supabase** e a API de login foi testada com o **Postman Desktop**, seguindo a abordagem de **teste caixa cinza**.

No teste caixa cinza o testador não tem acesso ao código-fonte do serviço (como seria na caixa branca), mas também não testa "às cegas" (como na caixa preta): ele conhece parte da estrutura interna, como o endpoint, os headers exigidos, o formato do body JSON e os códigos de resposta HTTP. Esse conhecimento permite planejar entradas específicas para cada comportamento esperado da API.

A ideia aqui era sair um pouco da teoria e ver na prática como se testa um login de verdade: mandar dados certos e errados pra API e conferir se ela responde do jeito que deveria.

# Objetivo da Atividade

- Configurar um projeto no Supabase com autenticação por e-mail e senha;
- Criar um usuário de teste;
- Entender a estrutura de uma requisição HTTP (método, URL, headers e body);
- Usar o Postman para montar, executar e validar requisições automaticamente;
- Executar os cenários obrigatórios: login válido, senha incorreta, usuário inexistente, campos vazios e credenciais inválidas;
- Registrar os resultados em uma planilha e documentar todo o processo neste README.

---

# Configuração do Supabase

### Como o projeto foi criado

1. Criei uma conta em [supabase.com](https://supabase.com) com o usuário **vinirochag33**.
2. Ao criar a conta, o Supabase gerou automaticamente o projeto **vinirochag33's Project**, no plano **Free**, com banco de dados na região **Canada (Central)** e status **Healthy**.
3. A URL do projeto ficou disponível na página inicial do painel (`https://amlbrxfmsnzifgmwbypl.supabase.co`).

![Projeto criado](prints/01-projeto-criado.png)
![Painel do Supabase](prints/02-painel-supabase.png)

### Tipo de autenticação utilizada

Foi utilizada a autenticação **por e-mail e senha** (provedor *E-mail* do Supabase Auth), acessada em **Authentication → Provedores de autenticação**. O provedor já vem com status **ATIVADO**. Também desativei a opção **Confirmar e-mail**, para que os usuários de teste pudessem fazer login sem precisar confirmar o endereço pela caixa de entrada.

![Autenticação por e-mail habilitada](prints/03-autenticacao-email-habilitada.png)

### Como o usuário foi criado

Em **Authentication → Usuários → Adicionar usuário → Criar novo usuário**, criei o usuário de teste informando e-mail e senha. O primeiro usuário criado foi `vini.rochag@gmail.com`; como o primeiro login no Postman falhou por divergência de senha (ver *Erros encontrados*), criei um segundo usuário, `vini.teste@gmail.com`, com uma senha conhecida, que foi o usado nos testes.

![Usuário criado](prints/04-usuario-criado.png)

### Credenciais da API

Em **Project Settings → API Keys** obtive:

| Informação | Onde encontrar | Uso nos testes |
|---|---|---|
| **API URL** | Project Settings → Data API (`https://<id>.supabase.co`) | variável `base_url` |
| **API KEY (anon / publishable)** | Project Settings → API Keys | variável `api_key` (headers `apikey` e `Authorization`) |

> A chave *anon/publishable* é pública por natureza (é a mesma usada por um front-end), por isso foi usada nos testes. A chave *service_role/secret* **não** foi usada nem publicada.

![Credenciais da API](prints/05-credenciais-api.png)
![Identificação do aluno no ambiente](prints/06-identificacao-aluno.png)

### Objetivo da configuração

O objetivo foi ter um serviço de autenticação real, com um usuário conhecido, para que os testes no Postman fossem feitos contra uma API de verdade, comparando o comportamento esperado (documentado) com o comportamento obtido.

---

# Configuração do Postman

### Workspace

No Postman Desktop, em **Workspaces → Create Workspace**, criei o workspace **testes supabase** do tipo *Internal* (privado) e *Blank workspace*, para manter os testes desta atividade separados de outros projetos. O tipo público não foi usado para não expor a API key.

![Workspace criado](prints/07-workspace-criado.png)

### Environment

Em **Environments → +**, criei o environment **Supabase Auth** com as variáveis abaixo e o selecionei no canto superior direito antes de executar as requisições.

| Variável | Descrição | Exemplo (valores reais ocultos) |
|---|---|---|
| `base_url` | URL da API do Supabase | `https://xxxx.supabase.co` |
| `api_key` | API KEY (anon/publishable) | `eyJhbGciOi...` |
| `email` | Usuário criado | `vini.teste@gmail.com` |
| `password` | Senha criada | `********` |
| `access_token` | Preenchida automaticamente pelo teste CT01 | — |

![Environment criado](prints/08-environment-criado.png)
![Variáveis configuradas](prints/09-variaveis-configuradas.png)

### Finalidade das variáveis

As variáveis evitam repetir URL, chave e credenciais em cada requisição. Se a chave ou a senha mudarem, basta alterar em um único lugar. Elas também evitam expor dados sensíveis dentro das requisições (as variáveis `api_key` e `password` foram marcadas como *secret*).

### Como o Postman foi utilizado

Importei a coleção **Supabase Auth – Testes Caixa Cinza** com uma requisição para cada cenário. Cada requisição tem, na aba **Scripts → Post-response**, testes automáticos em JavaScript (`pm.test`) que validam status HTTP, presença ou ausência do `access_token` e mensagens de erro. A coleção e o environment exportados estão na pasta [`/postman`](postman/).

![Organização do Postman](prints/10-organizacao-postman.png)

---

# Configuração das Requisições

| Item | Valor |
|---|---|
| **Endpoint** | `{{base_url}}/auth/v1/token?grant_type=password` |
| **Método HTTP** | `POST` |
| **Finalidade** | Autenticar um usuário com e-mail e senha e obter um `access_token` (JWT) |

O parâmetro `grant_type=password` informa ao serviço de autenticação (GoTrue) que o login será feito com usuário e senha. Usa-se `POST` porque as credenciais vão no corpo da requisição, e não na URL.

### Exemplo de Header

| Header | Valor | Finalidade |
|---|---|---|
| `apikey` | `XXXXX` (`{{api_key}}`) | Identifica o projeto no gateway do Supabase |
| `Authorization` | `Bearer XXXXX` (`Bearer {{api_key}}`) | Envia a chave no padrão Bearer |
| `Content-Type` | `application/json` | Informa que o body é JSON |

### Exemplo do Body JSON

```json
{
  "email": "usuario@email.com",
  "password": "123456"
}
```

No Postman o body usa as variáveis:

```json
{
  "email": "{{email}}",
  "password": "{{password}}"
}
```

![Endpoint configurado](prints/11-endpoint-configurado.png)
![Headers](prints/12-headers.png)
![Body JSON](prints/13-body-json.png)
![Requisição criada no Postman](prints/14-requisicao-postman.png)

---

# Execução dos Testes

Todos os cenários foram executados no Postman Desktop contra o projeto Supabase descrito acima. Em cada execução validei: **status HTTP**, **resposta JSON**, **mensagem de erro**, **access token** e **comportamento da autenticação**.

### Tabela de Cenários

| ID | Cenário | Entrada Utilizada | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|---|
| CT01 | Login válido | `vini.teste@gmail.com` + senha correta | Status 200 + access_token | **200 OK** (685 ms) – `access_token`, `token_type: bearer`, `refresh_token`, `expires_in` | OK (6/6) |
| CT02 | Senha incorreta | Usuário correto + `senhaErrada999` | Erro de autenticação | **400 Bad Request** – `invalid_credentials` / "Invalid login credentials" | OK (4/4) |
| CT03 | Usuário inexistente | `naoexiste.teste@exemplo.com` + `qualquer123` | Acesso negado | **400 Bad Request** – `invalid_credentials` / "Invalid login credentials" | OK (4/4) |
| CT04 | Campos vazios | `email: ""`, `password: ""` | Erro de validação | **400 Bad Request** – `validation_failed` / "missing email or phone" | OK (3/3) |
| CT05 | Credenciais inválidas | `email-sem-formato` + `123` | Mensagem de erro | **400 Bad Request** – `invalid_credentials` / "Invalid login credentials" | OK (3/3) |
| CT06 | API key inválida (extra) | Credenciais corretas + apikey `chave-invalida-123` | Requisição barrada | **401 Unauthorized** – sem `access_token` | OK (2/2) |

### CT01 – Login válido
Com o e-mail e a senha do usuário de teste, a API respondeu **200 OK** em 685 ms. O JSON trouxe o `access_token` (um JWT), `token_type: "bearer"`, `refresh_token`, `expires_in` e os dados do `user`. Os 6 testes automáticos passaram (status, token, tipo do token, refresh/expiração, e-mail conferindo e tempo de resposta abaixo de 2 s). O token foi salvo automaticamente na variável `access_token`.

![Login válido – status 200](prints/15-ct01-login-valido.png)
![Access token retornado e testes aprovados](prints/16-ct01-access-token.png)

### CT02 – Senha incorreta
Com o e-mail correto e a senha `senhaErrada999`, a API respondeu **400 Bad Request** com `error_code: "invalid_credentials"` e `msg: "Invalid login credentials"`. Nenhum token foi retornado. 4/4 testes aprovados.

![Senha incorreta](prints/17-ct02-senha-incorreta.png)

### CT03 – Usuário inexistente
Com um e-mail não cadastrado, a resposta foi **idêntica à do CT02**: 400, `invalid_credentials`, "Invalid login credentials". A API não informa se o erro foi no e-mail ou na senha, o que impede descobrir quais e-mails estão cadastrados (enumeração de usuários). 4/4 testes aprovados.

![Usuário inexistente](prints/18-ct03-usuario-inexistente.png)

### CT04 – Campos vazios
Com e-mail e senha vazios, a API respondeu **400** com um erro diferente dos anteriores: `error_code: "validation_failed"` e `msg: "missing email or phone"`. Ou seja, a requisição foi barrada na validação, antes mesmo da tentativa de autenticação. 3/3 testes aprovados.

![Campos vazios – resposta JSON](prints/19-ct04-campos-vazios.png)
![Campos vazios – testes](prints/19b-ct04-testes.png)

### CT05 – Credenciais inválidas
Com um e-mail sem formato válido (`email-sem-formato`) e a senha `123`, a API respondeu **400** com `invalid_credentials` / "Invalid login credentials". A mensagem de erro esperada foi retornada, mas a API **não fez uma validação específica do formato do e-mail**: tratou o caso como uma credencial errada comum. 3/3 testes aprovados.

![Credenciais inválidas – resposta JSON](prints/20-ct05-credenciais-invalidas.png)
![Credenciais inválidas – testes](prints/20b-ct05-testes.png)

### CT06 – API key inválida (cenário extra)
Mantendo e-mail e senha corretos, mas enviando uma apikey falsa, a API respondeu **401 Unauthorized** e não retornou token. Isso mostra que o gateway do Supabase barra a requisição antes da autenticação do usuário: mesmo com a senha certa, sem uma chave válida do projeto não há login. 2/2 testes aprovados.

![API key inválida](prints/21-ct06-apikey-invalida.png)

### Erros encontrados
- **Primeira execução do CT01 falhou** com `400 – invalid_credentials`. A URL e a API key estavam corretas (a API respondeu), mas a senha salva no environment não correspondia à senha do usuário. Resolvi criando um novo usuário (`vini.teste@gmail.com`) com uma senha conhecida e atualizando as variáveis `email` e `password`. Na nova execução o resultado foi 200 OK.
- **Importação da coleção no Postman:** na primeira tentativa só o environment foi importado. Ao colar o JSON da coleção como texto, o primeiro caractere (`{`) se perdeu e o Postman acusou que o conteúdo não era uma coleção. Depois de corrigir o JSON, a coleção foi importada com os 6 cenários.
- **Confirmação de e-mail:** a opção *Confirmar e-mail* estava ativa no Supabase e foi desativada, para evitar o erro `email_not_confirmed` nos testes.

![Erro no primeiro login (senha divergente)](prints/24-erro-primeiro-login.png)

---

# Registro dos Testes

Os testes foram registrados na planilha [`/planilha/planilha-testes.xlsx`](planilha/planilha-testes.xlsx), com os campos: **ID do teste, Cenário, Entrada, Resultado esperado, Resultado obtido, Status (Sucesso/Falha) e Observações**. Cada linha corresponde a uma requisição da coleção do Postman, com o mesmo ID (CT01 a CT06), o que permite rastrear cada resultado até a sua evidência na pasta `/prints`.

**Importância da documentação dos testes:** registrar entrada, resultado esperado e resultado obtido torna o teste reproduzível por outra pessoa, permite comparar execuções futuras (teste de regressão) e serve de prova objetiva quando um defeito é reportado para o time de desenvolvimento.

**Falhas identificadas:** todos os 6 cenários tiveram o resultado esperado (22 de 22 verificações automáticas aprovadas). Como ponto de atenção, foi registrado que a API não valida o formato do e-mail no login (CT05), devolvendo a mesma mensagem genérica de credencial inválida.

![Planilha preenchida](prints/22-planilha-preenchida.png)

---

# Resultados Obtidos

- **Cenários executados:** 6 (5 obrigatórios + 1 extra)
- **Cenários conforme o esperado:** 6 de 6
- **Verificações automáticas (pm.test):** 22 de 22 aprovadas
- **Login válido:** 200 OK, com `access_token` JWT do tipo `bearer`, além de `refresh_token` e `expires_in`
- **Senha incorreta, usuário inexistente e e-mail inválido:** todos retornaram 400 com a mesma mensagem genérica ("Invalid login credentials")
- **Campos vazios:** 400 com erro de validação próprio (`validation_failed` – "missing email or phone")
- **API key inválida:** 401 Unauthorized, barrada antes da autenticação
- **Tempo de resposta:** entre 417 ms e 1,39 s

| Status HTTP | Significado no teste | Cenários |
|---|---|---|
| 200 OK | Autenticado com sucesso | CT01 |
| 400 Bad Request | Credenciais erradas ou dados faltando | CT02, CT03, CT04, CT05 |
| 401 Unauthorized | Chave da API inválida | CT06 |

![Resultados dos testes automáticos do Postman](prints/23-resultados-testes-postman.png)

---

# Conclusão

**Os testes rodaram direitinho?** Sim! Rodei os 6 cenários no Postman contra o meu projeto do Supabase e todos deram o resultado esperado. No Runner deu 22 de 22 verificações passando, zero falha.

**A autenticação funcionou?** Funcionou. Com e-mail e senha certos a API devolveu 200 e o access token. Já com qualquer coisa errada (senha errada, usuário que não existe, campo vazio, e-mail estranho ou API key falsa) ela barrou o acesso e não gerou token nenhum.

**Dificuldades:** confesso que no começo me perdi um pouco no painel do Supabase, porque o projeto foi criado sozinho quando fiz a conta e os ícones do menu não têm nome, aí demorei pra achar a parte de Authentication. No Postman também apanhei pra importar a coleção: na hora de colar o JSON sumiu o `{` do começo e ele não reconhecia o arquivo. E o primeiro login deu erro porque a senha que eu coloquei no environment não era a mesma do usuário. Criei outro usuário com uma senha que eu sabia certinho e aí foi.

**Falhas encontradas:** nenhum teste falhou de fato. O que me chamou atenção foi o CT05: mandei um e-mail que nem tem formato de e-mail e a API não reclamou disso, só respondeu o mesmo "Invalid login credentials" de sempre. Não chega a ser um erro, mas dava pra validar melhor.

**O que dava pra melhorar:**
- validar o formato do e-mail antes de tentar logar;
- limitar quantas vezes dá pra errar a senha seguido, pra dificultar ataque de força bruta;
- pedir senha mais forte e ter opção de verificação em duas etapas (MFA);
- rodar essa coleção automaticamente (com o Newman, por exemplo) toda vez que o sistema mudar.

**Por que teste caixa cinza é importante em API:** como eu sabia o endpoint, os headers e o formato da resposta, deu pra montar testes bem direcionados, tipo o CT06, que testa só a API key mantendo o login certo, e conferir campos específicos do JSON como o `error_code`. Tudo isso sem ver uma linha do código do Supabase, que é basicamente a visão de quem vai integrar com a API (ou de alguém tentando invadir lendo a documentação). E comparando as respostas deu pra perceber umas coisas legais de segurança, como a API dar a mesma mensagem pra senha errada e pra usuário que não existe, o que impede alguém de descobrir quais e-mails estão cadastrados.

# RateIF Mobile

Aplicativo React Native + Expo integrado ao backend Node.js do RateIF.

## Requisitos

- Node.js LTS compatível com o SDK Expo do projeto.
- npm.
- Backend RateIF em execução.

## Instalação

Dentro de `mobile/`:

```bash
npm install
npm start
```

Para usar um celular na mesma rede do computador:

1. Copie `.env.example` para `.env`.
2. Configure `EXPO_PUBLIC_API_URL` com o IPv4 do computador que executa o backend e a porta (padrão `8080`). Exemplo: `http://192.168.1.25:8080`.
3. Em aparelho físico, não use `localhost` nem `127.0.0.1`.
4. Reinicie o Expo depois de alterar o `.env`: `npx expo start -c`.

### Diagnóstico de rede (escola)

Com o backend iniciado, abra no navegador do próprio celular `http://IP_DO_PC:8080/api/health`.

- Se aparecer um JSON com `"ok": true`, o celular alcança o processo Node.js. Se o app ainda falhar, investigue a rota específica, autenticação ou banco.
- Se não abrir, o problema está antes da lógica do aplicativo: IP incorreto, computadores em redes diferentes, isolamento do Wi-Fi, firewall do Windows/rede ou porta bloqueada.
- Se o backend estiver no mesmo computador em que o navegador está, teste também `http://localhost:8080/api/health` nesse computador.

O cliente mobile agora encerra requisições após 20 segundos e apresenta uma mensagem indicando URL/timeout, em vez de manter o carregamento indefinidamente. Esse timeout melhora o diagnóstico e a experiência, mas não desbloqueia firewall nem substitui a configuração de rede.

## Módulos

- Início e perfil, incluindo listagem e encerramento de sessões web/mobile.
- Mensagens internas entre ADMIN/COORDENACAO e PROFESSOR, com presença, não lidas e confirmação de leitura.
- Turmas, Conselho de Classe (VdC), Sistema de Avaliação do Aluno (SAA) ampliado e requerimentos.
- Administração de usuários, criação e edição de contas, indicadores, sessões globais e pré-cadastro de e-mails para `ADMIN`.

O aplicativo armazena access token e refresh token no SecureStore. A renovação é automática e rotativa; tokens antigos deixam de ser aceitos. O usuário pode encerrar sessões individuais pela tela Perfil, e o administrador pode revogar qualquer sessão na tela Administração.

## Configuração EAS

Para os perfis EAS `preview`, `preview-apk` e `production`, configure `EXPO_PUBLIC_API_URL` no painel do projeto Expo com a URL HTTPS pública real do backend. `EXPO_PUBLIC_API_URL` é uma configuração pública incorporada ao app; nunca coloque senhas, chaves de assinatura ou tokens de CI nela. Configure `EXPO_TOKEN` como segredo do provedor de CI.

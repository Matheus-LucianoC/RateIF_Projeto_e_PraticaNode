# RateIF — diagnóstico de conexão na rede da escola

Esta versão adiciona um endpoint de saúde e timeout no cliente mobile. Ela **não altera regras de negócio, autenticação ou esquema do banco** e não contorna firewalls.

## Teste controlado

1. No computador da escola, inicie MySQL e backend normalmente.
2. No próprio computador, abra `http://localhost:8080/api/health`. Deve retornar JSON com `ok: true`.
3. Descubra o IPv4 do computador com `ipconfig` (adaptador realmente conectado à rede usada pelo celular).
4. No celular, conectado ao Wi-Fi da escola, abra `http://IP_DO_PC:8080/api/health`.
5. Configure `mobile/.env` com `EXPO_PUBLIC_API_URL=http://IP_DO_PC:8080`, reinicie o Expo com `npx expo start -c` e repita o teste no app.

## Como interpretar

- **localhost no PC funciona, celular não abre o health:** investigar firewall do Windows, isolamento entre clientes Wi-Fi, VLAN/regras da rede escolar ou IP errado. O backend não está recebendo a requisição do celular.
- **health abre no celular, mas cadastro falha:** a conectividade básica existe; investigar endpoint de cadastro, resposta HTTP, autenticação, validação e acesso ao MySQL. Consulte o terminal do backend no momento do teste.
- **health abre, mas o app não:** conferir `EXPO_PUBLIC_API_URL`, limpar cache do Expo (`npx expo start -c`) e verificar logs do app.
- **localhost também falha no PC:** backend não iniciou, porta diferente ou erro de inicialização.

## Atenção à rede

Se o computador estiver conectado ao Wi-Fi da escola e o celular a outra rede (por exemplo, dados móveis/hotspot), o IP privado do computador geralmente não será alcançável diretamente. O teste precisa usar a mesma rede local, salvo se houver VPN ou servidor público configurado. Não desative o firewall da escola nem tente contornar políticas de rede; peça à equipe de TI a liberação autorizada da comunicação necessária.

## Timeout do mobile

O cliente aguarda até 20 segundos por requisição. Ao exceder esse prazo, mostra mensagem com a URL e orienta testar `/api/health`. O valor pode ser alterado por `EXPO_PUBLIC_API_TIMEOUT_MS` no `mobile/.env`.

# Política de Privacidade do REEN

Última atualização: 30 de dezembro de 2026.

O REEN é um aplicativo Android de chat com inteligência artificial. Ele não tem servidor próprio e o desenvolvedor não tem acesso aos dados de quem usa o aplicativo.

## Onde os dados ficam

- Conversas, memórias, configurações e chaves de API ficam no aparelho do usuário. Chaves e tokens de acesso são guardados cifrados com a chave de segurança do Android (AndroidKeyStore).
- Se o usuário optar por entrar com a conta Google, o REEN guarda uma cópia dos dados do aplicativo (conversas, memórias e preferências) na pasta oculta de dados do aplicativo no Google Drive do próprio usuário (appDataFolder). Essa pasta só é acessível pelo REEN na conta do usuário. Chaves de API e tokens nunca são enviados ao Drive, nem cifrados.
- O usuário pode usar o REEN de forma anônima, sem conta, e pode apagar os dados no próprio aplicativo ou desinstalando-o.

## Conta Google

Ao entrar com o Google, o REEN pede apenas identificação básica (nome e e-mail) e acesso à pasta oculta de dados do aplicativo no Drive. Permissões adicionais, como ler e-mail ou agenda, só são pedidas no momento em que o usuário aciona a função correspondente, e o usuário pode recusar. Os dados obtidos por essas permissões são usados somente para executar a função pedida, no aparelho do usuário. O REEN não vende dados, não usa dados para publicidade e não permite leitura humana dos dados, exceto quando o usuário pedir suporte ou por obrigação legal.

## Provedores de inteligência artificial

Para responder, o REEN envia o texto da conversa ao provedor de IA escolhido pelo roteamento do aplicativo, incluindo provedores gratuitos sem chave, que podem registrar as conversas conforme as políticas deles. O aplicativo avisa sobre isso. Memórias não são enviadas a provedor gratuito sem chave quando esse recurso está desligado, nem no modo Programação.

## Atualizações

O REEN verifica se há versão nova nas releases públicas deste repositório. Nenhum dado pessoal é enviado nessa verificação.

## Contato

Dúvidas sobre privacidade: jrenansoares@gmail.com

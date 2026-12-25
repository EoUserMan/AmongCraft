# AmongCraft

Servidor Minecraft Java + Bedrock, preparado com Paper, GeyserMC e Floodgate.

## Como iniciar

1. Abra a aba **Actions** deste repositório.
2. Selecione **AmongCraft Server**.
3. Toque em **Run workflow**.
4. Marque `accept_minecraft_eula` somente depois de ler e aceitar a [Minecraft EULA](https://www.minecraft.net/eula).
5. Execute o workflow.

O servidor roda por até 5 horas e 40 minutos nesta execução. O limite máximo de um job hospedado pelo GitHub é de 6 horas. Ao terminar normalmente, o workflow salva o mundo como artefato chamado `amongcraft-world`; baixe-o antes da próxima sessão e restaure-o no repositório/execução seguinte se quiser continuar o mesmo mundo.

## Importante: acesso dos jogadores

O GitHub Actions é um ambiente temporário de execução, não uma hospedagem de jogos. Este workflow prepara e inicia o servidor, mas **não cria automaticamente um endereço público para jogadores entrarem**. Também não é um servidor 24/7: a execução termina e o ambiente é descartado.

## Componentes

- Paper: servidor Java.
- GeyserMC: ponte para clientes Bedrock.
- Floodgate: autenticação de jogadores Bedrock.

## Segurança

Não coloque senhas, tokens ou chaves privadas no repositório. Use GitHub Actions Secrets quando uma integração exigir credenciais.

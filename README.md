# Simulação de tentativas de senha com Medusa e Kali Linux

Projeto de estudo sobre autenticação, registros de tentativas de acesso e medidas de proteção contra força bruta. O cenário proposto usa duas máquinas virtuais em rede isolada: Kali Linux como origem dos testes e uma máquina de laboratório como destino.

## Objetivo

Observar como um serviço registra tentativas de autenticação, comparar falhas e acertos em contas de teste e relacionar os resultados a controles como limitação de tentativas, MFA e monitoramento.

## Escopo do laboratório

- Ambiente local e isolado, com máquinas e contas de teste sob controle do participante.
- Serviços de exemplo: FTP, formulário HTTP e SMB, conforme disponibilidade no laboratório.
- Lista curta de credenciais fictícias e volume limitado de tentativas.
- Registro dos resultados em [resultado.md](resultado.md), sem divulgar senhas ou dados pessoais.

## Roteiro

1. Configure as VMs em uma rede **host-only** e faça um snapshot da máquina de destino.
2. Registre os endereços privados das VMs e confirme que apenas elas se comunicam.
3. Defina uma conta e uma senha de teste para cada serviço escolhido.
4. Execute a simulação da aula com Medusa apenas contra o destino do laboratório.
5. Compare a saída da ferramenta com os registros do serviço de destino.
6. Anote a quantidade de tentativas, o resultado observado e as limitações em `resultado.md`.
7. Refaça o teste após aplicar uma proteção e compare os registros.

## O que analisar

| Pergunta | Evidência esperada |
| --- | --- |
| O serviço registrou as tentativas? | Horários e eventos no log do destino |
| Houve autenticação válida? | Confirmação do serviço e da ferramenta, sem expor a senha |
| Uma proteção mudou o comportamento? | Comparação antes/depois de bloqueio ou limitação |
| O resultado se aplica fora do laboratório? | Limitações de versão, rede e configuração |

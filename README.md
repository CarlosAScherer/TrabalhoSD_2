# MPComm — Conta bancária replicada por multicast

Este projeto demonstra como a ordem de mensagens em um sistema distribuído pode afetar uma aplicação. Vários processos mantêm réplicas independentes de uma conta bancária e aplicam as mesmas transações recebidas por multicast. Como o protocolo garante a ordem das mensagens de cada emissor, mas não uma ordem global entre emissores, as réplicas podem terminar com estados diferentes.

## Integrantes

| Nome | Matrícula | E-mail |
|---|---|---|
| Carlos André Scherer | 202301429 | carlos.scherer@discente.ufg.br |
| Maria Michelle Rodrigues Amaral | 202401809 | mariaamaral@discente.com |

## Aplicação bancária

Todas as réplicas começam com o saldo definido por `BANK_INITIAL_BALANCE`, atualmente zero. Cada transação vale `TRANSACTION_AMOUNT`, atualmente 100 unidades:

- Processos com ID par enviam depósitos, que sempre são aceitos.
- Processos com ID ímpar enviam saques, aceitos somente quando há saldo suficiente.
- Um saque recusado não altera o saldo.

Cada processo aplica as transações na ordem em que as entrega. Por exemplo, se um saque chegar antes de um depósito, ele pode ser recusado; se chegar depois, pode ser aceito. Assim, receber o mesmo conjunto de mensagens não implica obter o mesmo saldo ou o mesmo histórico de saques.

O servidor de comparação apresenta, para cada réplica, o saldo e as quantidades de saques aceitos e recusados. Também compara as identidades das mensagens em cada posição da ordem de entrega e informa se os estados bancários convergiram.

## Componentes e comunicação

- **`peerCommunicatorUDP.py`** executa em cada peer. Envia e recebe mensagens UDP, aplica as transações bancárias e reporta o resultado ao servidor de comparação.
- **`GroupMngr.py`** mantém a lista de peers registrados e fornece seus endereços.
- **`comparisonServer.py`** inicia o experimento, recebe os registros dos peers e compara as ordens e os estados das réplicas.
- **`replicatedBank.py`** define como gerar e aplicar as transações da aplicação.
- **`constMP.py`** concentra endereços, portas, quantidade de peers e parâmetros da conta.

Os peers confirmam o recebimento das mensagens e retransmitem as que ainda não foram confirmadas por todos. Cada receptor armazena mensagens fora de ordem e as entrega em sequência para cada emissor (ordem FIFO). Entre emissores diferentes, a entrega segue a ordem de chegada local; não há garantia de ordem total. Portanto, as confirmações e retransmissões tornam o envio confiável para o experimento, mas não impedem divergências na aplicação.

As chamadas entre o servidor de comparação, o gerenciador e os peers usam XML-RPC sobre HTTP/TCP. A troca de transações entre peers usa UDP.

## Configuração e execução

É necessário usar Python e instalar a dependência `requests` nos computadores que executam os peers. Cada peer consulta um serviço externo para descobrir seu IP público.

1. Em `constMP.py`, configure `SERVER_ADDR` e `GROUPMNGR_ADDR` com o endereço público da máquina dos servidores. Ajuste `N` para a quantidade de peers que participarão do experimento; todos os processos devem usar o mesmo valor.
2. Na máquina dos servidores, inicie *GroupMngr.py*
3. Em cada máquina peer, inicie *peerCommunicatorUDP.py*
4. Quando todos os peers estiverem registrados, inicie na máquina dos servidores *comparisonServer.py*

5. Informe quantas mensagens cada peer deve enviar. Ao final, consulte a saída do servidor de comparação e os arquivos `logfile<ID>.log`, criados nos computadores dos peers.

## Setup
- Create one instance (virtual machine in the cloud) to run the two servers, and a number of instances (e.g., 6 in one cloud region, 2 on another) to run the peers.
- Edit *constMP.py* with the correct IP address of the instance where the two servers will run. Tip: allocate a fixed IP address (elastic IP in AWS jargon) to the server instance. Also edit the file to configure the number of peers processes in the experiment.
- On the server instance, run *GroupMngr.py*
- On the peer instances: run *peerCommunicatorUDP.py*
- Back on the server instance: run *comparisonServer.py*
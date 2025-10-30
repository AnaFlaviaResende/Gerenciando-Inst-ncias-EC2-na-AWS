# Gerenciando-Instâncias-EC2-na-AWS

Este repositório faz parte do desafio proposto pela DIO, com o objetivo de consolidar conhecimentos sobre o gerenciamento de instâncias EC2 na AWS

# O que é o EC2?

O EC2 (Elastic Compute Cloud) é um serviço da Amazon Web Services que fornece capacidade de computação escalável sob demanda na nuvem.

Em termos simples: ao invés de comprar servidores físicos, você “aluga” máquinas virtuais (chamadas de instâncias) que rodam no data-center da AWS.

A grande vantagem é a elasticidade (“Elastic”): você pode aumentar ou diminuir os recursos conforme a demanda, pagando pelo uso.

# Componentes básicos

Instância: é a máquina virtual que você executa.

AMI (Amazon Machine Image): um template que define sistema operacional + software + configuração base para instâncias.

Tipos de instância: diferentes configurações de CPU, memória, armazenamento e rede para adaptar ao seu caso de uso.

Armazenamento: por exemplo, volumes persistentes como o Amazon EBS (block-storage) que ficam além da vida da instância.

Segurança e rede: controle de acesso via key pairs (chaves), security groups, redes virtuais etc.

# Vantagens uso EC2

Rapidez e flexibilidade para criar ambientes de servidor sem precisar comprar hardware físico.

Escalabilidade: você ajusta a quantidade de instâncias conforme o tráfego/app demanda.

Modelos de pagamento sob demanda — paga-se pelo que usa, sem compromissos longos.

Grande variedade de usos: hospedar websites, APIs, bancos de dados, tarefas de processamento, etc.

# Definição de EC2 e papel dentro da AWS

Vantagens: elasticidade, controle, custo-flexível

Componentes: instância, AMI, tipos, armazenamento, rede/segurança

Fluxo básico: escolher AMI → setar key pair → configurar security group → lançar instância → conectar → realizar tarefa → encerrar

Boas práticas: desligar instâncias não usadas, escolher tipo adequado, cuidado com abertura excessiva de segurança

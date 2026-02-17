# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 17/02/2026   
Empresa: Abstergo Industries   
Responsável: Mariana Gonçalves

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Mariana Gonçalves. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1: Amazon Elastic Compute Cloud (AWS EC2)
- Serviço de computação em nuvem da AWS que permite a criação de servidores virtuais(instâncias) sob demanda.
- O uso do serviço AWS EC2 permite a troca de gastos em uma infraestrutura física por gastos na utilização de instâncias sob demanda. Assim a empresa evita gastos desnecessários com uma infraestrutura física que pode não ter toda a sua capacidade utilizada, já com o uso de instâncias a Abstergo Industries paga somente pelo uso das instâncias. Entretanto, a empresa teria a maior diminuição dos gastos quando o EC2 é integrado ao serviço da AWS Auto Scaling, onde esse serviço iria ajudar a gerenciar essas instâncias para evitar mais custos desnecessários com instâncias ligadas em momentos de menor utilização.


Etapa 2: Amazon Relational Database Service (AWS RDS)
- Serviço de gerenciamento de banco de dados relacional na nuvem da AWS
- O serviço AWS RDS é um gerenciador de bancos de dados relacionais que traz diversos recursos vantajoso para a Abstergo Industries que necessita de tal serviço em todas suas aplicações. O RDS gerencia backups, patches de software e possui detecção automática de falhas. Além disso, é compartível com mecanismos de bancos de dados populares no mercado, possui segurança incluida no serviço e eliminando a necessidade de uma infraestrutura física.
Assim a implementação do serviço evita gastos desnecessários com infraestrutura, equipe especializada e a empresa ira pagar apenas pelos uso do serviço.  

Etapa 3: Amazon Simple Storage Service (AWS S3)
- Serviço de armazenamento de objetos na nuvem da AWS.
- O serviço AWS S3 permite armazenamento de objetos na nuvem, reduzindo gastos desnecessários com infraestrutura, oferecendo alta durabilidade, segurança e escalabilidade. Para Abstergo Industries, uma farmácia, é importante guardar as receitas dos clientes, notas fiscais, documentos importantes e contratos em um ambiente seguro. Assim o S3 permite diminuição de diversas despesas e a empresa paga apenas com o que usa do serviço. Recomenda-se, mesmo com o serviço já possuindo sua própria segurança, a implementação do KMS para maior segurança de dados sensíveis.


## Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado, promove a redução de gastos com infraestrutura física e outros recursos, facilita o gerenciamento de banco de dados  e reforça segurança nos dados sensíveis da empresa, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos

- https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html
- https://docs.aws.amazon.com/pt_br/AWSEC2/latest/UserGuide/concepts.html
- https://docs.aws.amazon.com/pt_br/autoscaling/application/userguide/what-is-application-auto-scaling.html
- https://docs.aws.amazon.com/pt_br/AmazonRDS/latest/UserGuide/Welcome.html
- https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/Welcome.html

Assinatura do Responsável pelo Projeto: Mariana Gonçalves

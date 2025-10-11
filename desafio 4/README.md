# AWS CloudFormation

O **AWS CloudFormation** permite **modelar, provisionar e gerenciar infraestrutura na AWS como código (IaC)**. Use templates em YAML ou JSON para definir recursos (EC2, VPC, S3, RDS, IAM e outros) e automatizar a criação, atualização e remoção de ambientes.

## Principais recursos
- Infraestrutura como código (templates YAML/JSON).  
- Stacks e StackSets para agrupar e replicar recursos.  
- Change Sets para revisar alterações antes da aplicação.  
- Integração com CodePipeline, Config, Step Functions e outros serviços AWS.

## Benefícios
- Automação e padronização de ambientes.  
- Redução de erros manuais e maior previsibilidade.  
- Versionamento e reuso de templates (Git).  
- Replicação fácil entre contas e regiões.

## Exemplo rápido (YAML)
```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Exemplo simples — cria uma instância EC2 t2.micro

Resources:
  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t2.micro
      ImageId: ami-0c55b159cbfafe1f0
      Tags:
        - Key: Name
          Value: exemplo-cloudformation

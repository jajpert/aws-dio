AWS CloudFormation

O AWS CloudFormation é um serviço da AWS que permite modelar e provisionar recursos de infraestrutura de forma automatizada, segura e previsível. Ele utiliza templates em YAML ou JSON para descrever os recursos necessários, possibilitando a criação e gerenciamento de ambientes completos de maneira IaC (Infrastructure as Code).

✨ Principais Recursos

Infrastructure as Code (IaC)
Define e gerencia toda a infraestrutura em arquivos de template reutilizáveis.

Provisionamento automatizado
Cria e atualiza recursos da AWS (como EC2, VPC, S3, RDS, IAM e centenas de outros) de forma consistente e sem intervenção manual.

Gerenciamento de dependências
Ordena automaticamente a criação, alteração ou exclusão de recursos com base em suas dependências.

Stack Management
Agrupa recursos relacionados em stacks (pilhas), facilitando gerenciamento, atualização e exclusão de ambientes completos.

Controle de mudanças
Possui recurso de Change Sets, que mostra o impacto de alterações antes de aplicá-las.

Integração com outros serviços AWS
Funciona em conjunto com Step Functions, CodePipeline, Config, CloudTrail e muito mais.

🔧 Casos de Uso

Provisionamento de ambientes de desenvolvimento, teste e produção de forma consistente.

Automação de pipelines CI/CD, garantindo que a infraestrutura acompanhe a evolução da aplicação.

Replicação de ambientes em diferentes regiões ou contas AWS.

Gerenciamento de conformidade aplicando políticas e padrões de infraestrutura.

📌 Benefícios

Reduz erros humanos com provisionamento automático.

Facilita versionamento e rastreabilidade de mudanças (templates podem ser armazenados em Git).

Escalável e replicável em múltiplas regiões/contas.

Alinha desenvolvimento e operações com práticas de DevOps.

Sem custo adicional — você paga apenas pelos recursos criados.

👉 Resumindo: o AWS CloudFormation é a base da automação de infraestrutura na AWS, permitindo criar, atualizar e gerenciar recursos de forma previsível e repetível usando templates de código.
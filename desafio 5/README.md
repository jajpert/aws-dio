## ⚙️ Automação com AWS Lambda e Amazon S3

O uso combinado do **AWS Lambda** e do **Amazon S3** permite criar **tarefas totalmente automatizadas e sem servidores (serverless)**.  
O Lambda executa funções em resposta a eventos do S3 — como upload, exclusão ou modificação de arquivos — sem necessidade de provisionar infraestrutura.

### 🔹 Como funciona
1. Um arquivo é enviado, alterado ou removido em um bucket S3.  
2. Esse evento aciona automaticamente uma **Lambda Function** configurada como gatilho.  
3. A função executa tarefas como processamento de dados, redimensionamento de imagens, conversão de formatos ou movimentação de arquivos.  

### 🔹 Benefícios
- **Automação total** de processos baseados em eventos.  
- **Baixo custo**, pois o Lambda cobra apenas pelo tempo de execução.  
- **Alta escalabilidade** e sem necessidade de gerenciar servidores.  
- **Integração fácil** com outros serviços AWS (DynamoDB, SNS, CloudWatch, etc.).

### 🔹 Exemplos de uso
- Processar imagens enviadas ao S3 (redimensionar, comprimir, converter).  
- Ler arquivos CSV e salvar dados processados em um banco (como DynamoDB).  
- Gerar relatórios automaticamente após upload de novos dados.  
- Limpar ou arquivar arquivos antigos em buckets.  

### 💡 Em resumo
A integração entre **AWS Lambda** e **Amazon S3** é ideal para construir soluções **serverless, automáticas e escaláveis**, eliminando tarefas manuais e otimizando o fluxo de dados na nuvem.

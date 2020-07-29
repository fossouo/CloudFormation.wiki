Welcome to the CloudFormation wiki!


I - Stratégie de Migration : 

La migration vers une stack en cloud formation se fera en deux phases : 

- Migration Elastic Beanstalk et Cloudfront 
- Migration APIs Gateways et Code Pipeline 

II - Migration : 

1. Concernant la migration Elastic Beanstalk et CloudFront : 

Il peut-être nécessaire d'utiliser les blueprints des environnements Elastic Beanstalk existants, le plus important restant la capacité à renseigner les valeurs dans le template cloudformation au travers de l'interface graphique (console AWS). 

Example de template Elastic Beanstalk : https://github.com/awsdocs/elastic-beanstalk-samples

Example de template CloudFront : https://github.com/vkkis93/cloudformation-s3-cloudfront-template

2. Migration APIs Gateway : 

Une fois les tests des APIs Gateway terminé nous allons débuter la mise en place de CloudFormation sur ce module. 

Example de template API Gateway : https://github.com/getcft/aws-serverless-cf-template 

3. Migration CodePipeline : 

Une fois l'ensemble de la chaîne sous CloudFormation il ne restera plus qu'à finaliser la partie CI/CD avec CloudFormation. 


# Desafio 01

**Contexto:** Você acabou de receber um servidor Linux mal configurado [01-vm-01.ova](https://github.com/devopsbrasiloss/challenger/releases/tag/01-vm-01.ova-v1), todos os passos de configuração, bem como toda e qualquer alteração devem ser evidenciadas e documentadas em um relatório, o mesmo deve ser enviado a nossa equipe de RH para avaliação técnica. O documento deve ser claro e sucinto com relação aos procedimentos realizados evidenciado o porque se fazem necessários. Observo que na segunda etapa que será com nossa equipe técnica, você deverá apresentá-lo.

## Primeira parte:

1 - Importar o servidor mal configura no VirtualBox;

2 - Configurar uma senha para o usuario root, fulano e beltrano;

3 - Configurar acesso SSH ao host, de forma que não seja possível o acesso SSH diretamente como root;

4 - Configurar ip fixo no servidor;

## Segunda parte:

**OBS.:** A partir desta etapa, todas as operações devem ser feitas via acesso SSH.

**OBS. 2:** Os playbooks fornecidos não devem sofrer alterações.

1 - Rodar o 01-playbook-1 com o usuario fulano e beltrano, sem erros.

2 - Rodar o 01-playbook-2 com o usuario faluno, sem erros, de forma que não seja necessário informar a senha no momento de elevação de privilégios.

3 - Rodar o 01-playbook-3 com o usuario beltrano, sem erros, informado a senha do usuario root na elevação de privilégios.

4 - Rodar o 01-playbook-4 com o usuario beltrano, sem erros, em erros, de forma que seja necessário informar a senha no momento de elevação de privilégios.

5 - Criação de playbook para instalação servidor web Nginx e provisionamento de pagina Web:

   a. Instalação do Nginx, wget e curl via ansible.builtin.apt (via repositório);

   b. Configurar o Nginx para o serviço inicie no momento de boot;

   c. O index da pagina https://www.example.com/ deve ser baixado via ansible.builtin.get_url, wget ou curl e configurado como pagina inicial;

6 - Faça um script em bash que colete as seguintes informações e as mostre de maneira apresentável:

   • Horario de execução

   • Hostname

   • Endereço IP

   • Servidores DNS utilizados

   • Lista de pacotes instalados

   • Lista de hardware da maquina

7 - Você deve criar um playbook, que copie o script criado no passo 6, salvando sua saída em um arquivo e depois o envie para o no de controle que o ansible esteja sendo executado.

8 - Configura o servidor para registrar os logs de autenticação em /var/log/secure
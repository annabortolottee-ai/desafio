# desafio
 Criando Máquina Virtual no Microsoft Azure
 
Projeto realizado como parte da formação em **Fundamentos do Microsoft Azure - AZ-900** na plataforma DIO. O objetivo é aplicar os conceitos de computação em nuvem, focando na criação de máquinas virtuais com **alta disponibilidade** e **SLA garantido**, utilizando **Availability Zones** e estratégias de replicação de disco.

 🧠 Conceitos Aplicados

- Criação de Máquinas Virtuais (VMs) no Microsoft Azure
- Entendimento de SLAs: 99,9%, 99,95% e 99,99%
- Utilização de **Availability Zones** para alta disponibilidade
- Armazenamento com **Zone-Redundant Storage (ZRS)**
- Acesso remoto via RDP (Windows) ou SSH (Linux)
- Documentação técnica usando Markdown
- Versionamento e publicação com GitHub


🛠️ Etapas Realizadas

1. Acesso ao portal do Azure e criação de recurso de VM
2. Escolha de região com suporte a Availability Zones
3. Configuração da VM com:
   - Sistema operacional: Ubuntu 20.04 LTS
   - Zona de disponibilidade: 1
   - Disco com replicação: ZRS
4. Abertura de portas necessárias para acesso (SSH)
5. Testes de conectividade e monitoramento
6. Captura de evidências e documentação

 🔐 SLA Escolhido

| Tipo de Implantação       | SLA Esperado |
|---------------------------|--------------|
| VM única sem redundância  | 99,9%        |
| Availability Set          | 99,95%       |
| Availability Zones (usada) | 99,99%       |


📷 Imagens do Processo

As capturas de tela estão disponíveis na pasta `/images`:

- Criando a máquina virtual
- Escolhendo zona de disponibilidade
- Selecionando disco com ZRS
- Dashboard da VM funcionando

 🔗 Links úteis

- [Portal do Azure](https://portal.azure.com/)
- [Microsoft Docs - Criar VM](https://learn.microsoft.com/pt-br/azure/virtual-machines/windows/quick-create-portal)
- [DIO - Formação AZ-900](https://www.dio.me/curso-microsoft-az-900-certification)





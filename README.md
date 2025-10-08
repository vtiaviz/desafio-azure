# desafio-azure

# 💻 Laboratório: Máquinas Virtuais e SLA no Microsoft Azure

## 🎯 Objetivo
Consolidar o entendimento sobre **máquinas virtuais (VMs)** e **Acordos de Nível de Serviço (SLA)** no Azure, aplicando conceitos de **alta disponibilidade, redundância e zonas de disponibilidade**.

## 🧠 Conceitos abordados
Durante o laboratório, aprendi sobre:
- **SLA (Service Level Agreement):** porcentagem que define o tempo máximo de indisponibilidade de um serviço.
- **Zonas de Disponibilidade:** permitem distribuir recursos entre datacenters diferentes para garantir resiliência.
- **Conjuntos de Disponibilidade:** aumentam a tolerância a falhas dentro de uma mesma região.
- **Tipos de replicação de armazenamento:**
  - **LRS (Local Redundant Storage):** cópias dentro de um único datacenter.
  - **ZRS (Zone Redundant Storage):** cópias entre zonas na mesma região.
  - **GRS (Geo Redundant Storage):** cópias entre regiões geográficas diferentes.
  - **GZRS (Geo Zone Redundant Storage):** combina redundância geográfica e de zona.

## ⚙️ Passos realizados
1. Acesse o **Portal do Azure**.
2. Criei uma nova **Máquina Virtual Windows** (não finalizei a criação para evitar custos).
3. Explorei as **opções de disponibilidade** no momento da criação:
   - Conjuntos de disponibilidade
   - Zonas de disponibilidade
4. Analisei as **estratégias de replicação** no armazenamento.
5. Consultei as **documentações oficiais** diretamente no portal para entender o impacto de cada configuração no **SLA**.

## 📊 Exemplos de SLA e Inatividade
| SLA (%) | Inatividade semanal | Inatividade anual |
|----------|--------------------|-------------------|
| 99,0     | 1,68 horas         | 3,65 dias         |
| 99,9     | 10,2 minutos       | 8,76 horas        |
| 99,99    | 1,0 minuto         | 52,6 minutos      |
| 99,999   | 6 segundos         | 5,25 minutos      |

> Quanto maior o SLA, menor o tempo de inatividade permitido — mas maior o custo e a complexidade da infraestrutura.

## 🧩 Conclusão
Este laboratório me ajudou a compreender como o **planejamento de disponibilidade e replicação** impacta diretamente no **SLA e no custo** dos recursos no Azure.  
Aprendi que cada decisão de arquitetura deve considerar o **propósito do ambiente (teste ou produção)**, o **orçamento disponível** e o **nível de confiabilidade esperado**.

## 📸 Imagens
As capturas de tela estão disponíveis na pasta `/images`.

## 📚 Referências
- [Documentação oficial: Criar uma máquina virtual do Windows no Azure](https://learn.microsoft.com/pt-br/azure/virtual-machines/windows/quick-create-portal)
- [Documentação sobre SLA da Microsoft](https://learn.microsoft.com/pt-br/azure/virtual-machines/sla-overview)
- [GitHub Docs: Markdown Guide](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github)

---
title: Conceitos básicos de computação em nuvem
description: O que é computação em nuvem, vantagens, desvantagens, termos essenciais como SLA e multi-tenancy, e o modelo de responsabilidade compartilhada.
---

A computação em nuvem é a entrega de recursos de TI **sob demanda**, pela
internet, com pagamento conforme o uso. Em vez de comprar, instalar e manter
servidores físicos, a organização consome capacidade de processamento,
armazenamento e software de um provedor. Esta página reúne as ideias básicas para
entender o que a nuvem muda e quais cuidados ela traz.

## Conceitos fundamentais

### Da compra de equipamento ao pagamento por uso

Antes da nuvem, uma empresa que precisava de um sistema comprava servidores,
montava uma sala para eles, contratava pessoas para cuidar e dimensionava tudo
para o pior cenário de uso. Boa parte dessa capacidade ficava parada na maior
parte do tempo.

Na nuvem, essa lógica muda. O investimento inicial em equipamento, chamado de
**CapEx** (despesa de capital), é trocado por um gasto contínuo conforme o consumo,
chamado de **OpEx** (despesa operacional). A empresa contrata o que precisa agora e
ajusta depois, em vez de apostar em uma previsão de anos.

### Vantagens

A principal vantagem é a **redução do custo inicial**: não há grande investimento em
hardware para começar. A **escalabilidade e a elasticidade** permitem aumentar ou
diminuir os recursos conforme a demanda, o que ajuda em situações como um pico de
acessos em uma promoção. A **alta disponibilidade** vem do fato de os provedores
manterem redundância em várias regiões, de modo que a falha de um local não derruba
o serviço. E há o **acesso de qualquer lugar**: basta uma conexão com a rede.

### Desvantagens e riscos

A nuvem também traz cuidados. Há **dependência da conexão com a internet**: sem
rede, não há acesso. O **vendor lock-in** é a dificuldade de migrar de um provedor
para outro, porque os serviços e formatos ficam muito ligados a ele. Os dados ficam
sob responsabilidade de um terceiro, o que levanta **questões de segurança e
privacidade**, principalmente com leis como a LGPD. E os **custos podem ser
imprevisíveis** quando o consumo não é monitorado, já que pagar por uso também
significa pagar por desperdício.

## Termos importantes

| Termo | Significado |
| --- | --- |
| **On-demand** | Recurso criado quando o usuário precisa, sem esperar atendimento humano |
| **Pay-per-use** | Cobrança conforme o consumo real |
| **Multi-tenancy** | Vários clientes compartilham a mesma infraestrutura, com seus dados isolados |
| **SLA** | Acordo de nível de serviço: o que o provedor promete, como a disponibilidade |
| **Vendor lock-in** | Dependência de um provedor que dificulta a troca |

O **SLA** costuma expressar a disponibilidade em porcentagem. Um serviço com 99,9%
de disponibilidade pode ficar fora do ar cerca de 8,8 horas por ano, porque 0,1% de
um ano de 8.760 horas dá 8,76 horas. Parece pouco, mas a diferença para 99% (mais
de 87 horas por ano) é grande, e é por isso que esses números importam.

## Responsabilidade compartilhada

A nuvem **não elimina** a necessidade de segurança. O que existe é a divisão de
responsabilidades entre provedor e cliente, conhecida como **modelo de
responsabilidade compartilhada**. De forma geral, o provedor cuida da segurança
**da** nuvem, ou seja, dos data centers, dos servidores e da rede. O cliente cuida
da segurança **na** nuvem: seus dados, suas contas, suas permissões e a
configuração dos serviços que contratou.

Essa divisão varia conforme o modelo de serviço. Quanto mais o provedor entrega
pronto, menos coisas sobram para o cliente configurar, mas os dados e os acessos
continuam sendo dele. Veja mais em [Modelos de serviço](/nuvem/modelos-de-servico/).

:::caution
Muitos incidentes na nuvem acontecem por erro de configuração do cliente, como um
armazenamento deixado aberto ao público por engano, e não por falha do provedor.
:::

## Exemplo

Imagine uma pequena loja que lança um aplicativo. Sem a nuvem, ela precisaria
comprar servidores para o dia de maior movimento e mantê-los o ano todo. Com a
nuvem, contrata poucos recursos no início e aumenta a capacidade na época de
promoções, pagando só pelo que usar. Em compensação, passa a depender do provedor
e precisa acompanhar os custos e configurar bem a segurança dos seus dados.

## Revisão

- Nuvem é a entrega de recursos de TI sob demanda, com pagamento por uso.
- Ela troca o **CapEx** (compra de equipamento) pelo **OpEx** (gasto conforme o
  consumo).
- Vantagens: menor custo inicial, elasticidade, alta disponibilidade e acesso de
  qualquer lugar.
- Riscos: dependência da conexão, vendor lock-in, segurança e privacidade, e custos
  imprevisíveis.
- Na **responsabilidade compartilhada**, o provedor cuida da segurança da nuvem e o
  cliente cuida da segurança na nuvem.

## Exercícios

Tente responder antes de abrir o gabarito.

**1.** O que muda quando uma empresa troca CapEx por OpEx ao adotar a nuvem?

<details>
<summary>Ver resposta</summary>

Em vez de um grande investimento inicial em equipamento (CapEx), ela passa a ter um
gasto contínuo conforme o consumo (OpEx), contratando e ajustando os recursos
conforme a necessidade.

</details>

**2.** O que é vendor lock-in?

<details>
<summary>Ver resposta</summary>

É a dependência de um provedor específico, que torna difícil migrar para outro
porque serviços e formatos ficam muito ligados a ele.

</details>

**3.** Um SLA promete 99,9% de disponibilidade ao ano. Quantas horas o serviço pode
ficar fora do ar?

<details>
<summary>Ver resposta</summary>

0,1% de 8.760 horas dá cerca de **8,8 horas** por ano.

</details>

**4.** No modelo de responsabilidade compartilhada, quem cuida da segurança dos
dados do cliente?

<details>
<summary>Ver resposta</summary>

O **cliente**. O provedor cuida da segurança da nuvem (data centers, servidores e
rede), e o cliente cuida da segurança na nuvem, que inclui seus dados, contas,
permissões e configurações.

</details>

## Referências

- [NIST SP 800-145: The NIST Definition of Cloud Computing](https://csrc.nist.gov/pubs/sp/800/145/final)
- Armbrust, M. et al. *A View of Cloud Computing*. Communications of the ACM,
  v. 53, n. 4, 2010.

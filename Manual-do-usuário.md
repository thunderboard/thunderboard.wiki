# Orientações Gerais

Este manual de usuário foi desenvolvido com o intuito de ajudar no desenvolvimento e manuseio dos equipamentos de hardware neles citados. Quaisquer alterações ou modificações feitas nesse documento ou nos itens de hardware não terão seu suporte garantido.

Neste manual tentaremos abordar de forma abrangente o desenvolvimento do S.O. nas suas diversidades e possibilidades, tentando exemplificar situações e procedimentos. Quaisquer dúvidas que possam surgir na leitura deste conteúdo podem ser facilmente sanadas pelo seu vasto suporte obtido pela comunidade. Além de orientações diretas, oferecemos também uma quantidade significativa de documentação dedicada através da seção específica. 

# Apresentação

A Thunderboard possui um hardware desenvolvido sob o conceito de SoM - System on Module - em que os elementos principais, como processador e memórias, se encontram em uma placa auxiliar, na forma de um componente único, integrado e soldado na placa principal. Isso permite que modificações na placa principal sejam feitas com muita facilidade, proporcionando ainda a total flexibilidade que o cliente precisa para que se desenvolva sua própria, otimizando os periféricos e a mecânica de acordo com sua aplicação.

A Thunderboard foi pensada para ser utilizada como plataforma de desenvolvimento para profissionais e estudantes, ou até mesmo como produto, sendo integrado em soluções que precisem de processamento embarcado de alta capacidade, mas que não abram mão de custo reduzido.

O SoM utilizado é o MDP i.MX28, também totalmente desenvolvido e fabricado no Brasil pela iTech. Com base no i.MX28, um ARM9™ da Freescale que já possui embarcado o BSP - Board Support Package - para Linux©, otimizado para atender grande variedade de aplicações. O Módulo de Processamento i.MX28 é ideal para projetos de equipamentos eletrônicos e sistemas embarcados de aplicações industriais, multimídia e conectividade. Seu tamanho reduzido permite o desenvolvimento de equipamentos compactos, personalizados e de longo ciclo de vida, conciliando baixo custo, alto desempenho e flexibilidade. O encapsulamento Castellation do módulo permite montagem simplificada e dispensa o processo mais complexo como o para componentes BGA.

Apesar de oferecer o acesso para cartão micro SD e Pen Drives, o módulo de processamento da Thunderboard já possui memória Flash NAND embarcada, permitindo que o equipamento tenha toda sua aplicação carregada no próprio hardware, dispensando o uso de mídias removíveis e aumentando a confiabilidade do equipamento, característica bastante desejada quando utilizado em aplicações industriais. Nesse conceito a Thunderboard se torna ideal para projetos de equipamentos eletrônicos e sistemas embarcados de aplicações industriais, multimídia e conectividade, seja como hardware de apoio na fase de desenvolvimento quanto como produto. 

# A placa

A Thunderboard disponibiliza todas as interfaces e linhas de hardware presentes no SoM MDP, USBs 2 host e 1 device, cartão micro SD, porta ethernet 10/100, debug serial TTL, conector para alimentação externa e duas barras duplas de 62 pinos cada.

# Aplicações

Sendo a Thunderboard um hardware cujo sistema é baseado na compilação a partir do Yocto Project, suas aplicações se tornam praticamente infinitas, uma vez que se adapta facilmente a diversos ambientes, dos mais simples aos mais complexos.

Seu sistema embarcado se comunica diretamente com os periféricos, tendo assim o desenvolvimento de aplicações facilmente implementadas em C, e com os módulos de Phyton e programação interpretável instalado a implementação de uma nova camada para comunicação do hardware e do software se torna ainda mais rápida.

Embora a Thunderboard seja vendida já com uma compilação Linux© feita pelo Yocto Project gravada em sua memória Flash interna, esse kit chamado Thunderboard pode ser compilado com um SDK (Software Development Kit) utilizando ferramentas de automação e debug baseados no IDE (Integrated Development Environment) Eclipse. Como um produto completo, a Thunderboard suporta ainda o projeto Xenomai que baseando se no conceito de RTOS (Real Time Operating System) é uma framework para a plataforma Linux©.
Hardware

# Especificações técnicas

* Núcleo 454MHz ARM926EJ-S com cache 16KB/32KB
* Memória NAND Flash interna de 512 MB
* Memória DDR2 RAM de 128 MB
* Unidade de gerenciamento de energia com conversores DC-DC internos, com suporte a baterias de Li-lon
* Ethernet com suporte a IEEE 1588
* Interface CAN dual
* Controlador LCD com touch screen
* Interface USB OTG com PHY embarcado
* Interface USB Host com PHY embarcado
* Conversores Analógico-Digital: 8 canais 12 bits e um canal 2 MSPS
* Sensor de temperatura com proteção térmica
* Conectividade: UART, SSP, SDIO, SPI, I2C, I2S
* GPIO de 3.3V
* Possibilidade de customização de processador: i.MX283 ou i.MX285

# Identificando seus componentes
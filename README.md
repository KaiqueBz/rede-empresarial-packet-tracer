# Rede empresarial no Cisco Packet Tracer

Projeto acadêmico em equipe de Engenharia de Software. A simulação representa uma matriz e três filiais, com 120 estações previstas, quatro roteadores e três servidores centralizados. O objetivo foi separar os setores em VLANs sem perder a comunicação entre as unidades.

## Decisões do projeto

- Quatro VLANs por unidade: administrativo, operação, TI e IoT. Portas de acesso conectam os dispositivos, e enlaces tronco 802.1Q carregam as VLANs até o roteador.
- Sub-redes IPv4 /24 para as redes locais e /30 para os enlaces WAN ponto a ponto. O DHCP é distribuído por unidade.
- A matriz concentra DNS, web e e-mail. As filiais têm rota padrão para a matriz, com rotas de retorno para as redes de cada filial.

## O que foi verificado

Na demonstração, uma estação da filial 2 alcançou três servidores da matriz. O `tracert` até o servidor web mostrou três saltos: gateway da filial, roteador da matriz e destino. Isso não valida todos os fluxos, nem representa uma implantação real.

A [nota técnica](docs/topologia-e-validacao.md) separa os resultados observados das verificações que ainda faltam. Esta versão é documental: não inclui o arquivo `.pkt`.

# Rede empresarial no Cisco Packet Tracer

Projeto acadêmico em equipe de Engenharia de Software. O cenário simula **uma matriz e três filiais**, com 120 estações previstas, quatro roteadores e três servidores centralizados. O desafio foi manter os setores separados na rede local e, ainda assim, permitir que as filiais acessassem os serviços da matriz.

## Topologia

```mermaid
flowchart TD
    M["Matriz: DNS, web e e-mail"]
    M ---|WAN /30| F1["Filial 1"]
    M ---|WAN /30| F2["Filial 2"]
    M ---|WAN /30| F3["Filial 3"]
```

Cada unidade tem quatro VLANs em redes IPv4 `/24`: administrativo, operação, TI e IoT. O DHCP local fornece os parâmetros de rede. Os enlaces WAN usam `/30`, com dois endereços utilizáveis por enlace. O roteamento entre unidades é estático: as filiais apontam para a matriz, que mantém rotas de retorno.

## O que verificamos na demonstração

| Verificação | Resultado registrado |
| --- | --- |
| Estação da Filial 2 até os três servidores da matriz | A estação alcançou os três endereços IP |
| `tracert` até o servidor web | Três saltos: gateway da filial, roteador da matriz e destino |

O teste confirma o caminho a partir da estação usada na demonstração. Não comprova que todas as VLANs e filiais foram testadas, nem que DNS, web e e-mail funcionaram de ponta a ponta. A [nota técnica](docs/topologia-e-validacao.md) separa a evidência do roteiro de revisão.

## Como reproduzir

Baixe [rede-empresarial.pkt](rede-empresarial.pkt) e abra o arquivo no Cisco Packet Tracer. Confira IP, máscara, gateway e DNS de uma estação da Filial 2. Teste primeiro os três servidores por IP. Use `tracert` para identificar o caminho até o servidor web e teste a resolução por nome separadamente.

**Escopo deste repositório:** documentação técnica e arquivo de simulação fornecido pelo autor para o projeto acadêmico em equipe. Os resultados descritos vieram da demonstração apresentada pela equipe; esta cópia não foi reexecutada no Packet Tracer após o upload.

# Topologia e validação

```text
                  Matriz: DNS, web e e-mail
                   /          |          \\
                /30          /30          /30
             Filial 1     Filial 2     Filial 3
```

Cada unidade tem dois switches de acesso, um roteador e um ponto de acesso. A simulação usa VLANs 10, 20, 30 e 40 para administrativo, operação, TI e IoT, respectivamente. O roteamento entre VLANs usa subinterfaces 802.1Q.

| Cenário | Resultado registrado |
| --- | --- |
| Estação da filial 2 até os três servidores da matriz | Conectividade IP observada |
| Traceroute da filial 2 até o servidor web | Gateway local, roteador da matriz e servidor web |

## Verificações para uma próxima revisão

1. Conferir a distribuição de IP, máscara, gateway e DNS em uma estação de cada VLAN.
2. Em cada filial, distinguir testes por IP dos testes de resolução de nomes.
3. Verificar a rota de ida e de retorno até o servidor web.
4. Validar HTTP e uma troca de e-mails fictícios de ponta a ponta.

Esse roteiro não é um relatório de testes executados. O cenário é acadêmico e fictício. Use o [arquivo de simulação](../rede-empresarial.pkt) para repetir as verificações no Cisco Packet Tracer.

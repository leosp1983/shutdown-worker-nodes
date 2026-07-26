# shutdown-worker-nodes

## Objetivo

Realiza o desligamento (`poweroff`) e a religação (`poweron`) dos worker nodes do OpenShift corporativo, incluindo o scale down/up de todas as aplicações que rodam neles.

## Como funciona

O playbook (`ocp.yml`) roda em `jumphost2.example.local`, autentica na API do OpenShift corporativo e, conforme `estado`:

- `poweroff`: valida que os nodes do 3scale não estão `Ready` (role `node3scale`); escala para 0 réplicas todos os Deployments/DeploymentConfigs/StatefulSets dos namespaces marcados com `node = worker-node`, com pausas entre cada tipo de recurso (role `scale-down`); em seguida faz o drain dos nodes com label `region = apps` e os desliga no vCenter (role `drain`).
- `poweron`: valida que os infra nodes estão `Ready` (role `infranode`); liga os worker nodes no vCenter, aguarda, inicia os serviços `docker`/`atomic-openshift-node`, valida o status e faz o uncordon (role `uncordon`); em seguida escala de volta os Deployments/DeploymentConfigs/StatefulSets e, por fim, ajusta manualmente para as réplicas originais (>1) uma lista extensa de projetos/recursos específicos, definida em `pods.yml` (role `scale-up`).

Por fim, faz logout da API do OpenShift.

## Requisitos

- Ansible com acesso SSH a `jumphost2.example.local` e aos worker nodes.
- Acesso à API do OpenShift corporativo e ao vCenter.
- Coleções `community.okd`, `kubernetes.core` e `community.vmware`.

## Uso

```bash
ansible-playbook ocp.yml --vault-password-file .vault_pass -e estado=poweroff
# ou
ansible-playbook ocp.yml --vault-password-file .vault_pass -e estado=poweron
```

## Variáveis

- `estado`: `poweroff` ou `poweron`.
- `userocp` / `passocp`: credencial de acesso à API do OpenShift (vault, `group_vars/all.yml`).
- `uservcenter` / `passvcenter`: credencial de acesso ao vCenter (vault, `group_vars/all.yml`).
- `user` / `pass`: credencial SSH dos nodes (vault, `group_vars/all.yml`).

## Segurança

Hostnames internos (`oviedo03.orizon.local`, `openshift-corp.orizon.local`, `sintra01.orizon.local`) foram substituídos por valores genéricos. Em `pods.yml`, o nome da empresa embutido em namespaces e nomes de recursos próprios (ex.: `plataforma-orizon-dev`, `orizon-preproc-*`) foi genericizado; nomes de seguradoras/parceiros reais usados como sufixo de recursos (ex.: `bradesco`, `cassi`, `sulamerica`) e nomes de produtos/ferramentas de terceiros (ex.: `sailpoint`, `cherwell`, `sonarqube`) foram mantidos, por serem identificadores funcionais reais, não nomes escolhidos pela empresa para este projeto. O `group_vars/all.yml` é um arquivo inteiro criptografado com `ansible-vault` e foi mantido como está.

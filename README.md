# braintown

**Transforme um computador parado num servidor de verdade, com um consultor ao lado.**

braintown é uma skill para o [Claude Code](https://claude.com/claude-code) que faz o papel de consultor de servidor doméstico. Ela ajuda qualquer pessoa a transformar uma máquina física numa "VPS em casa" e a cuidar dela depois. Serve para PC ou Mac antigo, notebook, mini PC, Raspberry Pi ou servidor usado.

> *English summary:* braintown is a Claude Code skill that acts as a home-server consultant. It interviews you, assesses your hardware, and guides you step by step from a bare machine to a hardened, backed-up home server: OS choice, remote access behind CGNAT, Time Machine, VPS backups, containers, monitoring, and safely hosting AI agents. Content is in Brazilian Portuguese, with Brazil-specific costs and constraints.

## Por que existe

Os tutoriais de homelab são escritos por e para quem já trabalha com tecnologia. Uma família que quer guardar fotos, uma pequena empresa que precisa de backup ou alguém que quer rodar agentes de IA em casa precisa de outra coisa: alguém que pergunte antes de mandar comprar ou formatar, que diga quando **não** vale a pena auto-hospedar e que faça a conta de energia.

A braintown nasceu da transformação real de um Mac mini 2012 em servidor Ubuntu. Tudo o que deu errado nessa jornada virou passo de processo:
- a ventoinha que não acelerava no Linux;
- a placa de rede que não voltou depois de uma queda de energia;
- o disco que o instalador quis usar no lugar do certo;
- o backup que, do jeito planejado, não funcionaria.

Depois veio uma pesquisa ampla, com fontes, para generalizar o conhecimento a qualquer máquina e qualquer pessoa.

## O que ela faz

- **Entrevista antes de recomendar.** A ordem de decisão é hardware → objetivo → quem mantém. Ela pergunta o que acontece se os dados sumirem e quem cuida do servidor se você viajar.
- **Conduz por fases:**
  1. **Aprender:** pesquisa da plataforma (Linux roda? tem driver? AVX2? religa sozinho após queda?).
  2. **Fundação:** instalação conferida pelo serial do disco, SSH só por chave, firewall, religar após queda testado, VPN mesh, usuário isolado para agentes, teste de calor e vigia de rede.
  3. **Proteção:** disco de backup verificado, Time Machine via Samba, cópia de uma VPS puxada de casa, 3-2-1 e restauração testada.
  4. **Serviços e operação:** containers, atualizações, monitoramento e alertas no celular.
  5. **Expansão:** mais máquinas, réplicas e agentes.
- **Diz quando não fazer:** e-mail próprio, serviço público sem mantenedor, fotos sem cópia fora de casa, espelho de disco tratado como backup.
- **Escolhe o sistema pelo caso:** Ubuntu ou Debian puros, OpenMediaVault para quem quer NAS com interface gráfica, Proxmox, TrueNAS ou Unraid quando o hardware pede. Inclui os cuidados com caixas USB de várias baias.
- **Faz contas:** cada watt ligado 24 h custa cerca de R$ 8–9 por ano. Às vezes a máquina velha sai mais cara que uma nova.
- **Hospeda agentes de IA com segurança:**
  - fichas de hospedagem de Hermes, OpenClaw, n8n, OpenHands, Open WebUI, CLIs do Claude/Codex/Gemini e outros;
  - integração casa ↔ VPS por A2A e MCP;
  - controles mapeados ao OWASP Agentic Top 10.
- **Conhece o Brasil:** CGNAT nas operadoras, quedas de energia, tarifas, LGPD para pequenas empresas e impostos de importação.

## Regras que ela segue

- Nada que apague dados sem mostrar o alvo exato (modelo, serial, tamanho) e você confirmar.
- Senhas nunca no chat.
- Nenhum agente de IA enxerga os backups nem a rede de casa.
- Backup só conta depois de uma restauração testada.

## Instalação

```bash
git clone https://github.com/edugarretanoia/braintown ~/.claude/skills/braintown
```

Ou baixe o ZIP pelo botão **Code → Download ZIP** e copie a pasta para `~/.claude/skills/braintown`.

Depois, no Claude Code, chame `/braintown` ou só descreva o que quer:

> "Tenho um Mac mini antigo parado. Dá para virar servidor de backup?"
> "Quero rodar agentes de IA em casa sem arriscar meus arquivos."
> "Meu servidor caiu depois de uma queda de luz."

## Onde ficam os seus dados

A skill não guarda nada dentro dela. O estado de cada máquina fica em `~/servidores/<maquina>/` (`estado.md`, `hardware.md`, `pesquisa/`), criado a partir de `modelos/maquina/`. **Não publique essa pasta:** ela terá IPs, seriais e nomes de usuário.

## Conteúdo

| Caminho | O que é |
|---|---|
| `SKILL.md` | Instruções da skill |
| `referencias/consultoria-servidor-domestico.md` | Pesquisa com fontes: hardware, sistemas, rede, backup, serviços, IA, perfis, Brasil |
| `referencias/ecossistema-agentes.md` | Fichas de hospedagem de agentes, A2A × MCP, OWASP Agentic Top 10 |
| `modelos/maquina/` | Modelos de `estado.md` e `hardware.md` |
| `modelos/smb-timemachine.conf` | Samba para Time Machine |
| `scripts/` | Vigia de rede, religar após queda (Mac Intel), turbo desligado, mbpfan, Docker rootless, bloqueio de rede local para agentes, preparo de disco de backup com trava por serial |

## Avisos

- As referências são de **dezembro de 2026**. Versões, preços e falhas de segurança mudam rápido; a skill pede para confirmar antes de recomendar.
- Os scripts foram testados numa máquina real, mas cada máquina é diferente. Leia antes de rodar. O script de disco só formata com serial, tamanho e `--sim-apagar` conferidos, e recusa o disco do sistema.
- Use por sua conta e risco (ver licença).

## Contribuindo

Issues e pull requests são bem-vindos, sobretudo relatos de outras máquinas (modelo, o que funcionou, o que quebrou) e correções nas referências com fonte.

## Licença

[MIT](LICENSE). Use, modifique e redistribua à vontade.

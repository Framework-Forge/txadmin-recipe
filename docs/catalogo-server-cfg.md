# Catálogo a partir do server.cfg

Análise de `server.cfg` e 7 arquivos incluídos. Foram encontrados 63 recursos em comandos ativos. A pasta `resources/[clone-resources-i.a.]` foi excluída da busca.

Dos 63 recursos ativos no CFG, 2 foram excluídos da distribuição por decisão do proprietário. Os 61 restantes correspondem a 53 scripts padrão, 3 recursos oficiais CFX e 5 scripts da Loja. Com `forge-sk8`, a Loja tem 6 entradas e a distribuição soma 62 recursos únicos. `ped_model` e `props` já fazem parte dos 53 scripts padrão.

O diretório de instalação já verificado para os pacotes da receita foi preservado. O diretório observado no servidor está na tabela.

| Recurso | Origem no CFG | Pasta encontrada | Destino no catálogo |
| --- | --- | --- | --- |
| `mapmanager` | `server.cfg:93` | `resources/[cfx-default]/[managers]/mapmanager` | CFX pela receita |
| `baseevents` | `server.cfg:94` | `resources/[cfx-default]/[system]/baseevents` | CFX pela receita |
| `spawnmanager` | `server.cfg:95` | `resources/[cfx-default]/[managers]/spawnmanager` | CFX pela receita |
| `oxmysql` | `server.cfg:99` | `resources/[ox]/oxmysql` | Receita |
| `glitch-minigames` | `server.cfg:100` | `resources/[standalone]/glitch-minigames` | Receita |
| `pr_bridge` | `server.cfg:101` | `resources/[pierre]/pr_bridge` | Receita |
| `forge-core` | `server.cfg:104` | `resources/[forge]/forge-core` | Receita |
| `ox_inventory` | `server.cfg:106` | `resources/[ox]/ox_inventory` | Receita |
| `Renewed-Banking` | `server.cfg:107` | `resources/[standalone]/Renewed-Banking` | Receita |
| `pr_carkeys` | `server.cfg:108` | `resources/[vehicle_system]/pr_carkeys` | Receita |
| `pr_3dsound` | `server.cfg:110` | `resources/[standalone]/pr_3dsound` | Receita |
| `ox_doorlock` | `server.cfg:117` | `resources/[ox]/ox_doorlock` | Receita |
| `forge-loadscreen` | `server.cfg:122` | `resources/[forge]/forge-loadscreen` | Receita |
| `space_spawn` | `server.cfg:123` | `resources/[forge]/space_spawn` | Receita |
| `forge-backpack` | `server.cfg:124` | `resources/[forge]/forge-backpack` | Receita |
| `forge-gym` | `server.cfg:125` | `resources/[forge]/forge-gym` | Loja |
| `forge-radialmenu` | `server.cfg:126` | `resources/[forge]/forge-radialmenu` | Receita |
| `forge-rental` | `server.cfg:127` | `resources/[forge]/forge-rental` | Loja |
| `pr_mileage` | `server.cfg:128` | `resources/[vehicle_system]/pr_mileage` | Receita |
| `forge-smallresources` | `server.cfg:129` | `resources/[forge]/forge-smallresources` | Receita |
| `forge-garage` | `server.cfg:130` | `resources/[forge]/forge-garage` | Receita |
| `forge-chat` | `server.cfg:131` | `resources/[forge]/forge-chat` | Receita |
| `forge-dk` | `server.cfg:132` | `resources/[forge]/forge-dk` | Receita |
| `forge-crafting` | `server.cfg:133` | `resources/[forge]/forge-crafting` | Receita |
| `pma-voice` | `server.cfg:134` | `resources/[voice]/pma-voice` | Receita |
| `forge-siren` | `server.cfg:135` | `resources/[forge]/forge-siren` | Receita |
| `forge-hud` | `server.cfg:136` | `resources/[forge]/forge-hud` | Receita |
| `forge-pause` | `server.cfg:137` | `resources/[forge]/forge-pause` | Receita |
| `forge-fps` | `server.cfg:138` | `resources/[forge]/forge-fps` | Loja |
| `forge-jobcenter` | `server.cfg:139` | `resources/[forge]/forge-jobcenter` | Receita |
| `forge-product` | `server.cfg:140` | `resources/[forge]/forge-product` | Loja |
| `forge-boss` | `server.cfg:141` | `resources/[pierre]/forge-boss` | Receita, aguarda release |
| `pr_animateConfig` | `server.cfg:142` | `resources/[pierre]/pr_animateConfig` | Receita |
| `forge-appearance` | `server.cfg:148` | `resources/[clothing]/forge-appearance` | Receita |
| `forge-pack-clothing` | `server.cfg:149` | `resources/[clothing]/forge-pack-clothing` | Receita |
| `Renewed-Weathersync` | `server.cfg:155` | `resources/[standalone]/Renewed-Weathersync` | Receita |
| `scully_emotemenu` | `server.cfg:156` | `resources/[standalone]/scully_emotemenu` | Receita |
| `pr_elevator` | `server.cfg:157` | `resources/[standalone]/pr_elevator` | Loja |
| `Syn_Sit` | `server.cfg:158` | `resources/[standalone]/Syn_Sit` | Receita |
| `screencapture` | `server.cfg:159` | `resources/[standalone]/screencapture` | Receita |
| `xt-prison` | `server.cfg:160` | `resources/[standalone]/xt-prison` | Receita |
| `forge-police` | `server.cfg:161` | Sem manifesto confirmado | Excluído da distribuição |
| `ps-dispatch` | `server.cfg:165` | `resources/[standalone]/ps-dispatch` | Receita |
| `mm_radio` | `server.cfg:171` | `resources/[voice]/mm_radio` | Receita |
| `forge-npwd` | `server.cfg:172` | `resources/[voice]/forge-npwd` | Receita |
| `forge-npwd-shop` | `server.cfg:173` | `resources/[voice]/forge-npwd-shop` | Receita |
| `forge-npwd-banking` | `server.cfg:174` | `resources/[voice]/forge-npwd-banking` | Receita |
| `forge-npwd-weather` | `server.cfg:175` | `resources/[voice]/forge-npwd-weather` | Receita |
| `forge-npwd-garage` | `server.cfg:176` | `resources/[voice]/forge-npwd-garage` | Receita |
| `forge-npwd-management` | `server.cfg:177` | `resources/[voice]/forge-npwd-management` | Receita |
| `forge-npwd-mail` | `server.cfg:178` | `resources/[voice]/forge-npwd-mail` | Receita |
| `forge-npwd-housing` | `server.cfg:179` | `resources/[voice]/forge-npwd-housing` | Receita |
| `forge-housing` | `server.cfg:185` | `resources/[housing]/forge-housing` | Receita |
| `forge-realtor` | `server.cfg:186` | `resources/[housing]/forge-realtor` | Receita |
| `cdn-fuel` | `server.cfg:192` | `resources/[vehicle_system]/cdn-fuel` | Receita |
| `bob74_ipl` | `server.cfg:198` | `resources/[mapping]/bob74_ipl` | Receita |
| `patoche_paleto_airport_minimap` | `server.cfg:199` | Sem manifesto confirmado | Excluído da distribuição |
| `patoche_paleto_airport` | `server.cfg:200` | `resources/[mapping]/patoche_paleto_airport` | Receita |
| `driver_license` | `server.cfg:201` | `resources/[mapping]/driver_license` | Receita |
| `paletopd` | `server.cfg:202` | `resources/[mapping]/paletopd` | Receita |
| `prision_bolingbroke` | `server.cfg:204` | `resources/[mapping]/prision_bolingbroke` | Receita |
| `ped_model` | `server.cfg:210` | `resources/[props-and-peds]/ped_model` | Receita |
| `props` | `server.cfg:211` | `resources/[props-and-peds]/props` | Receita |

## Pendências de pacote

- `forge-boss`. A seleção padrão inclui o recurso em `[pierre]`. O GitHub não retornou uma release estável pública com ZIP. Esse pacote é necessário para instalar a receita completa.
- `forge-product` e `forge-sk8` já têm entrada na Loja e aguardam ZIP em uma release estável pública.

Os CFGs e recursos operacionais da base não foram editados. O SQL e as versões fixadas dos pacotes existentes foram preservados.

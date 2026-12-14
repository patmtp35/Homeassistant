# Zero Export DS3 – micro-onduleurs APsystems pilotés par Home Assistant

Limiter la production des micro-onduleurs APsystems DS3 pour éviter l'injection sur le réseau quand la batterie (Victron MultiPlus-II en ESS) est pleine, tout en gardant l'autoconsommation.

## Matériel

| Onduleur | Emplacement | Modèle | Panneaux |
|---|---|---|---|
| 4541 | Marquise | DS3-L | 2 × 330 W |
| 9138 | Carport avant | DS3-H | 2 × 450 W |
| 2916 | Toit garage | DS3 (880 VA) | 2 × 450 W |
| 9839 | Carport milieu | DS3 (880 VA) | 2 × 450 W |
| 5156 | Mur garage arrière (sud-ouest) | DS3 | 1 × 450 W |

- Passerelle : ECU-R Pro, lue et pilotée par l'intégration HACS `apsystems_ecu_reader` (API locale, pas Modbus).
- Une limite par onduleur : entités `number.inverter_<numéro de série>_maxpwr`, de 20 à 500 W. Le pilotage onduleur par onduleur est voulu : il permet de régler chaque onduleur selon la puissance de ses panneaux. Pour cette raison, le passage à l'intégration Modbus, qui ne propose qu'une limite globale, a été écarté.
- Mesure réseau : `sensor.gx_device_grid_power_l1` (Victron GX).

> Dans ce dépôt public, les numéros de série des onduleurs sont masqués : `XXXXXXX24541` remplace le numéro complet. Pour réimporter un fichier, remettre les numéros de série réels.

## Automations

| Automation | Rôle |
|---|---|
| ⚡ Zero Export DS3 - Contrôle Incrémental | Boucle toutes les 30 s. Si `zero_export_ds3_actif` est ON et que le réseau passe sous −tampon (export), baisse chaque slider d'un pas fixe. Si le réseau dépasse 0 (import), monte chaque slider d'un pas fixe. Si le booléen est OFF, remet les sliders à 500 W. |
| Zero Export DS3 - Remontée Urgente Décharge MP2 | Si le MP2 reste en `discharging` 1 min avec le zéro export actif et un SOC > 97 %, monte tous les sliders d'un coup. |

Automations liées, non sauvegardées ici : l'activation saisonnière (du 1er mai au 15 octobre, sur absorption/float ou SOC > 99 %, coupure si SOC < 97 % ou production ECU < 100 W) et le reset quotidien à 00h30 (sliders à 500 W).

### Réglages

- Pas fixes : −20 / +15 W pour 4541, 9138 et 5156. −50 / +38 W pour 2916 et 9839 : ces deux 880 VA sont corrigés d'un facteur 0,4.
- Tampon d'export toléré : 120 W en absorption, sinon `input_number.zero_export_tampon_reseau_w` (70 W).
- Remontée urgente : +80 W (+200 W sur les deux 880 VA).
- Un pas proportionnel a été testé en septembre 2026 et abandonné : il provoquait un yoyo.

## Versions

### V1 – état au 14/12/2026 (`V1/`)

Version en service depuis le 06/11/2026 (cadence 30 s) et le 27/11/2026 (SOC repointé après la migration batterie). L'historique détaillé est dans la `description` de chaque automation.

Limite connue : chaque cycle hors zone morte réécrit les 5 sliders, même quand ils sont déjà en butée (20 ou 500 W). Chaque écriture prend environ 2,3 s vers l'ECU, et APsystems recommande au moins 300 s entre deux mises à jour (usure flash).

### V2 – 14/12/2026 (`V2/`) : écriture seulement si la valeur change

Seul changement par rapport à V1 : chaque `number.set_value` est maintenant précédé d'une condition qui compare la nouvelle valeur à la valeur actuelle du slider. Le slider n'est réécrit que si elles diffèrent.

- **Contrôle Incrémental** : les 10 écritures des branches baisse et hausse sont protégées. La branche par défaut (remise à 500 W) était déjà protégée globalement depuis le 09/10/2026 et n'a pas changé.
- **Remontée Urgente** : les 5 écritures sont protégées.
- Pas, cadence, tampon et conditions sont identiques à V1 : la régulation ne change pas.

Exemple, onduleur 4541, branche baisse :

```yaml
- if:
    - condition: template
      value_template: "{{ (([floor, s4541 - step_down] | max | round(0)) | int(0)) != (s4541 | int(0)) }}"
  then:
    - action: number.set_value
      target: {entity_id: number.inverter_XXXXXXX24541_maxpwr}
      data:
        value: "{{ [floor, s4541 - step_down] | max | round(0) }}"
```

Effet attendu : quand les sliders sont en butée (tous à 500 W avec de l'import, ou à 20 W avec de l'export), il n'y a plus aucune écriture vers l'ECU, contre 5 toutes les 30 s avant. Le reste du temps, rien ne change.

Vérifié le 14/12/2026 : les deux automations se chargent, et les cycles qui suivent se terminent sans erreur. La condition a été testée à la main : elle bloque l'écriture en butée et la laisse passer sinon. L'effet réel sur la régulation ne pourra être vu qu'au retour du zéro export saisonnier (mai).

Retour arrière : réimporter les fichiers de `V1/` (en remettant les numéros de série réels).

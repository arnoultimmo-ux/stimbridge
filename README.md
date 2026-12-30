# StimBridge : synchroniser un Compex Wireless sur un Mac récent (M1, M2, M3, M4…), sans Rosetta

*[English below](#english)*

Le logiciel de synchronisation Compex pour Mac est prévu pour les processeurs Intel. Sur un Mac à puce Apple sans Rosetta, la télécommande n'est plus synchronisée avec compexwireless.com. StimBridge le remplace : il envoie vos séances sur votre compte et charge vos objectifs et programmes dans la télécommande.

> **Outil non officiel et gratuit.** StimBridge n'est ni édité, ni approuvé, ni pris en charge par Compex, DJO ou Enovis. « Compex » est une marque de son propriétaire, citée ici seulement pour indiquer la compatibilité. Fourni sans garantie, à utiliser à vos risques.

**[⬇ Télécharger StimBridge](https://github.com/arnoultimmo-ux/stimbridge/releases)**

> **Préversion.** Les échanges avec la télécommande et le serveur ont été validés sur un vrai Compex Wireless avec la version dont StimBridge est tiré. L'app StimBridge elle-même n'a encore été essayée qu'avec une télécommande simulée. Le code source n'est pas publié pour le moment.

## Compatibilité

| | |
|---|---|
| Mac | puce Apple, macOS 14 ou plus récent. Essayé uniquement sous macOS 27.3 |
| Télécommande | Compex Wireless, logiciel interne 1.6, modèle 0/16/255 : synchronisation réussie avec la version dont StimBridge est tiré |
| SP 6.0, SP 8.0, FIT 5.0 | **non essayés**, vos retours sont les bienvenus |
| Mac Intel, Windows | non pris en charge |

## Installation

1. Retirez l'ancien logiciel Compex s'il fonctionne encore : les deux ne peuvent pas se partager la télécommande.
2. [Téléchargez](https://github.com/arnoultimmo-ux/stimbridge/releases) puis décompressez `StimBridge-1.0.zip` et glissez **StimBridge** dans le dossier Applications.
3. Ouvrez-le. macOS le bloque, car l'app n'est pas validée par Apple. Si vous faites confiance à sa provenance, allez dans Réglages Système > Confidentialité et sécurité, puis cliquez sur « Ouvrir quand même » ([explications d'Apple](https://support.apple.com/fr-fr/102445)).
4. Branchez la télécommande en USB et allumez-la, puis cliquez sur « Relancer le test ».
5. Cliquez sur « Activer la synchronisation ».

Ensuite, branchez la télécommande et appuyez sur sa **4ᵉ touche**. L'app n'a pas besoin de rester ouverte.

### Essai sans risque, conseillé pour un modèle non essayé

Avant d'activer la synchronisation, cette commande interroge l'appareil et le serveur sans rien écrire dans la télécommande :

```bash
/Applications/StimBridge.app/Contents/MacOS/stimbridge-agent --dry-run
```

## Bon à savoir

- **Séances :** elles sont effacées de la télécommande après l'envoi, comme avec le logiciel d'origine. StimBridge en garde d'abord une copie dans `~/Library/Application Support/StimBridge/Seances`.
- **Mise à jour du logiciel interne :** si le serveur en demande une, StimBridge s'arrête sans rien modifier. Faites-la avec le logiciel officiel sur un PC ou un Mac Intel. L'option `--allow-firmware` existe, mais n'a jamais été essayée sur un vrai appareil : une écriture ratée pourrait le rendre inutilisable.
- **Données :** StimBridge ne communique qu'avec le serveur de synchronisation Compex. Il lui transmet ce que transmet le logiciel d'origine : numéro de série, modèle, versions et séances. Il s'y présente avec le numéro de version 2.3 du logiciel d'origine. Rien n'est envoyé aux auteurs de StimBridge.
- **Stimulation :** StimBridge ne crée ni ne modifie aucun programme, il transporte ceux du serveur Compex.

## En cas de problème

Ouvrez StimBridge, cliquez sur « Copier le rapport » et collez-le dans un [nouveau message](https://github.com/arnoultimmo-ux/stimbridge/issues) : le numéro de série y est masqué. Le journal est dans `~/Library/Logs/StimBridge.log`. Il peut contenir un code d'association : ne le publiez pas pendant une association.

## Désinstallation

Cliquez sur « Désactiver la synchronisation », puis mettez l'app à la corbeille. Pour installer une nouvelle version, désactivez aussi la synchronisation avant de remplacer l'app.

---

<a id="english"></a>
# StimBridge: sync a Compex Wireless on Apple Silicon Macs, without Rosetta

Compex's Mac sync software was built for Intel processors. On an Apple Silicon Mac without Rosetta, the remote no longer syncs with compexwireless.com. StimBridge replaces it: it uploads your sessions and loads your objectives and programs into the remote.

> **Free, unofficial tool.** Not made, approved or supported by Compex, DJO or Enovis. "Compex" is a trademark of its owner, used here only to describe compatibility. Provided without warranty, use at your own risk.

**[⬇ Download StimBridge](https://github.com/arnoultimmo-ux/stimbridge/releases)**

> **Pre-release.** The exchanges with the remote and the server were validated on a real Compex Wireless with the version StimBridge is derived from. The StimBridge app itself has only been tried with a simulated remote so far. The source code is not published for now.

**Compatibility:** Apple Silicon, macOS 14 or later (only tried on macOS 27.3). One Compex Wireless remote (firmware 1.6, model 0/16/255) synced successfully with the version StimBridge is derived from. SP 6.0, SP 8.0 and FIT 5.0 are **untested**. Intel Macs and Windows are not supported.

**Install**

1. Remove the original Compex software if it still runs: both cannot share the remote.
2. [Download](https://github.com/arnoultimmo-ux/stimbridge/releases) and unzip `StimBridge-1.0.zip` and drag **StimBridge** to Applications.
3. Open it. macOS blocks it because Apple has not checked the app. If you trust where you got it, go to System Settings > Privacy & Security and click "Open Anyway".
4. Plug in the remote, switch it on and click "Run test again".
5. Click "Enable sync". From then on, plug in the remote and press its **4th button**.

With an untested model, try this first. It writes nothing to the remote:

```bash
/Applications/StimBridge.app/Contents/MacOS/stimbridge-agent --dry-run
```

**Good to know**

- Sessions are erased from the remote after upload, as with the original software. A copy is saved first in `~/Library/Application Support/StimBridge/Seances`.
- If the server asks for a firmware update, StimBridge stops and changes nothing. Use the official software on a PC or an Intel Mac. The `--allow-firmware` option has never been tried on a real device and a failed write could make it unusable.
- StimBridge only talks to Compex's sync server. It sends what the original software sends (serial number, model, versions, sessions) and reports the original software's version number, 2.3. Nothing is sent to StimBridge's authors.
- It never creates or changes stimulation programs.
- To report a problem, click "Copy report" (the serial number is masked) and paste it in a [new issue](https://github.com/arnoultimmo-ux/stimbridge/issues). The log is in `~/Library/Logs/StimBridge.log`, in French.
- To uninstall or update, click "Disable sync" first.

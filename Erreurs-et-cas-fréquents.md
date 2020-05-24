Le but de cet page n'est pas de faire un tutoriel complet à l'annotation du corpus Geste, ni de se substituer à la documentation fournie par Cattex2009, mais simplement de synthétiser quelques cas fréquents et signaler quelques particularités dans l'annotation des textes du corpus.

# Mots fréquents homographes à distinguer

⚠ **Attention aux distinctions entre** 
- ne1 (ne, n', nen) / ne2 (ne, ni, n') (ADVneg / CONcoo)  ; 
- se (CONsub) / si (ADVgen) ; 
- en1 (PRE) et en2 (ADV) ; 
- cant1 (&lt; quando, qui peut être ADVint, ADVsub, CONsub, ADVgen) et cant2 (&lt; quantum) ;
- ce1 pronom démonstratif neutre (ço en AN) et ce2 (cis, ce, ces) cf. cel, cest ;
- TL (aussi AND) distingue :  ainz (&lt; ANTES), avant, au contraire ≠ ainc (&lt; *ANQUE, cf. FEW), jamais (plus rare). Les graphies des manuscrits sont par contre à peu près interchangeables (ainz, ainc, aincs, einz, etc.)

**Attention également à quelques nuances d'étiquetage, selon la doc. de Cattex2009:**
- « car initial est `ADVgen` lorsqu’il précède un subjonctif d’ordre ou un impératif. Dans 
les autres cas, il est `CONcoo` » ;
- « es/as/ais [TL ez] dans la construction es vos est `ADVgen` ».

# Quelques erreurs à éviter

## Erreurs observées dues à des modèles de lemmatisation fautifs

* pas _aller_ mais _aler_
* pas _sarazin_, mais _sarrasin_
* pas _tenir_, mais _tenir1_
* pas _des_ mais _des2_
* pas _mu_ mais _mu1_ (&lt; MUTUS)
* Ogier le _danois_, pas `NOMcom`, mais `NOMpro`

Vérifier qu'il ne reste plus de lemmes inconnus (`&lt;unknown&gt;`).

## Quelques distinctions de lemmes

* chastel (CASTELLUM) ≠ chatel (cheptel)
* ferrer ≠ ferir (frapper)
* font1 (fonts baptismaux) ≠ fonz (&lt; FUNDUS, cours d'eau ou fond, etc.)
* mal2 (mât) ≠ mal1 (mal)
* marz (mois de mars) ≠ marc1 (marc d'argent)
* mi1 (note de musique) ≠ mi2 (moitié)
* put (adj.) ≠ pute (nom)

# Pronoms

**⚠ pour les pronoms à la distinction entre régime direct (r, le pronom est COD) et régime indirect prépositionnel ou non prépositionnel** (i, le pronom est COI, et se trouve derrière une préposition ou non). 

Par ex ; _il li dit sa pensee_ = il dit sa pensee [COD] à lui [COI]

Autre ex. : _Karles mes sire vos rendra toz voz drois_ = Karles rendra toz voz drois [COD] vos [COI]

## Pronoms relatifs ou interrogatifs

**Tableau synthétique**

|     | Masc. et fém.                            | Neutre            | Lemmes TL       |
|-----|------------------------------------------|-------------------|-----------------|
| CS  | qui, ki (dial., surt. AN et E., que, ke) | qui, ki ; que, ke | qui ; que2, que3|
| CR1 | que, ke                                  | que, ke           | que2, que3      |
| CR2 | cui, qui ; coi, quoi                     | coi ; quoi        | cui ; coi2      |

**C'est un peu compliqué, chez TL, au niveau des lemmes pour _que_ ** (surtout quand on le confronte à la vision Cattex), qui distingue :

- **que1 (&lt; quam)** : Vergleichspart. ; qu', ke (8; 6; 26) => que comparatif (al. als), par ex. plus tost…que …, plus bel que…, n'en a que…, fors que…, etc. ; dans Cattex, il s'agit du que CONsub, avec le lemme que1 [peut-être aussi que ADVgen, dans ne…que, ne mais que]
- **que2 (&lt; qui, quem, quam, quod)** : pron. rel., adv. rel. ; qu', ke (8; 9; 18) => que PROrel, (la chose que j'ai mangée…), avec le lemme que2,
- **que3 (&lt; quid)** : pron. interrog. ; qu', ke (8; 19; 34) => que PROint, avec le lemme que3
- **que4 (&lt; quia)** : conjunct. ; ques, ke (8; 23; 28) => que conj. sub., (al. daß), par ex. il avint que… ; aussi consécutif, il fist tant que…, etc., dans Cattex, c'est aussi le que CONsub, avec le lemme que4

N.B. : Cattex a également un **que ADVgen**, « dans la négation restrictive (ne [...] que) est étiqueté <ADVgen> ; idem dans la construction ne [...] mais [...] que [...] ou ne [...] mais [...] ». On lui donne également le lemme que1. Ex. Franceis se taisent, ne mais que Guenelun.

## Pronoms personnels

<!-- TODO: convertir les tables suivantes en markdown selon cet exemple
|pers.|                   |Lemme retenu|
|-----|-------------------|------------|
|1 sg.|CS  je, …, gié     |  je        | 
|     |CR me, mei, moi, mi|  je        |
|2 sg.|CS tu (pic. te)    |tu|
|     |CR te, tei, toi, ti    |tu|
-->

<table border="0" cellspacing="0" cellpadding="0">
            <tr>
                <td><p
                    >**pers.**</p></td>
                <td colspan="6"><p
                   > </p></td>
                <td><p>**Lemme retenu**</p></td>
            </tr>
            <tr>
                <td><p>1
                    sg.</p></td>
                <td colspan="6"><p
                   >CS  je, …, <span>gié</span></p><p>CR
                        me, <span>mei, moi</span><span>, </span><span
                           >mi</span></p></td>
                <td><p
                    >je</p></td>
            </tr>
            <tr>
                <td><p>2
                    sg.</p></td>
                <td colspan="6"><p
                   >CS tu (<span>pic</span>. te)</p><p>CR
                        te, <span>tei, toi, ti</span></p></td>
                <td><p
                    >tu</p></td>
            </tr>
            <tr>
                <td><p>3
                    sg.</p></td>
                <td><p
                    >masc.</p><p>CS il, ilh, i</p><p>CR le, <span
                       >lui</span></p><p>CRI li, <span
                            >lui</span></p></td>
                <td colspan="3"><p
                   >fém.</p><p>ele</p><p>la (pic. le), <span
                       >li, lei, lié</span></p><p>li, <span
                            >li, lei, lié</span></p></td>
                <td><p
                    >neutre</p><p>il, el</p><p>le, lo,… </p><p
                       ></p></td>
                <td><p
                    >réfl.</p><p> </p><p>se, <span>sei,
                    </span><span>soi</span></p></td>
                <td><p>il ;
                    <span>soi1</span></p></td>
            </tr>
            <tr>
                <td><p><span
                   >1</span>
                    <span>pl</span>.</p></td>
                <td colspan="6"><p
                   >nos, nus</p></td>
                <td><p
                    >nos1</p></td>
            </tr>
            <tr>
                <td><p><span
                   >2</span>
                    <span>pl</span>.</p></td>
                <td colspan="6"><p
                   >vos, vus</p></td>
                <td><p>vos</p></td>
            </tr>
            <tr>
                <td><p><span
                   >3</span>
                    <span>pl</span>.</p></td>
                <td colspan="2"><p
                   >masc.</p><p>CS il, ilh, i</p><p>CR
                        le<span>s, </span><span>els, eus</span></p><p
                           >CRI <span>lor, </span><span>els,
                                eus</span></p></td>
                <td><p
                    >fém.</p><p>ele<span>s, els, eus</span></p><p
                       >les, <span>eles, els, eus</span></p><p
                            >lor, <span>eles, els, eus</span></p></td>
                <td colspan="3"><p
                   >réfl.</p><p> </p><p>se, <span
                       >sei, soi</span></p></td>
                <td><p
                    >il</p></td>
            </tr>
        </table>


## Pronoms, déterminants et articles possessifs : les paradigmes et leurs lemmes ⛄

**Rappel de la distinction traditionnelle: **

Celle-ci oppose « article » possessif, faible, et adjectif possessif fort.
Les deux paradigmes sont distincts au sg., mais en grande partie communs au pl. TL propose des lemmes pour chaque personne.

### « article » possessif, possesseur unique

<table border="0" cellspacing="0" cellpadding="0">
			<tr>
				<td></td>
				<td colspan="2"><p>Masc.</p></td>
				<td colspan="2"><p>Fém.</p></td>
				<td><p>Lemme <span>TL</span></p></td>
			</tr>
			<tr>
				<td><p> </p></td>
				<td><p>Sg.</p></td>
				<td><p>Pl.</p></td>
				<td><p>Sg.</p></td>
				<td><p>Pl.</p></td>
				<td><p> </p></td>
			</tr>
			<tr>
				<td><p>1<span>re</span> pers.</p></td>
				<td><p>CS <span>mes</span><span>, </span><span>mis </span><span>(AN)</span></p><p>CR
							<span>mon, mun</span> (AN<span>)</span>, <span
							>men</span> (pic.)</p></td>
				<td><p>mi</p><p>mes</p></td>
				<td><p><span>ma</span>, <span>me</span><span> (pic.)</span></p></td>
				<td><p>mes</p></td>
				<td><p>mon1</p></td>
			</tr>
			<tr>
				<td><p>2<span>e</span> pers.</p></td>
				<td><p>CS <span>tes, tis</span></p><p><span>CR </span><span>ton</span><span>,
							</span><span>tun, ten</span></p></td>
				<td><p>ti</p><p>tes</p></td>
				<td><p><span>ta</span>, <span>te</span></p></td>
				<td><p>tes</p></td>
				<td><p>ton4</p></td>
			</tr>
			<tr>
				<td><p>3<span>e</span> pers.</p></td>
				<td><p>CS <span>ses</span></p><p><span>CR </span><span>son</span><span>,
							</span><span>sun</span><span>,
					</span><span>sen</span></p></td>
				<td><p>si</p><p>ses</p></td>
				<td><p>sa<span>, </span>se</p></td>
				<td><p>ses</p></td>
				<td><p><span>son4</span>
					</p><p>(en réalité, pas une vraie entrée, mais un renvoi à suen<span
							>…</span>)</p></td>
			</tr>
		</table>


### Adjectif possessif fort, possesseur unique

<table border="0" cellspacing="0" cellpadding="0">
			<colgroup>
				<col width="69" />
				<col width="210" />
				<col width="92" />
				<col width="206" />
				<col width="65" />
				<col width="127" />
			</colgroup>
			<tr>
				<td><p> </p></td>
				<td colspan="2"><p>Masc.</p></td>
				<td colspan="2"><p>Fém.</p></td>
				<td><p>Lemme <span>TL</span></p></td>
			</tr>
			<tr>
				<td><p> </p></td>
				<td><p>Sg.</p></td>
				<td><p>Pl.</p></td>
				<td><p>Sg.</p></td>
				<td><p>Pl.</p></td>
				<td><p> </p></td>
			</tr>
			<tr>
				<td><p>1<span>re</span> pers.</p></td>
				<td><p>CS
							<span>m</span><span>i</span><span>e</span><span>n</span><span>s</span><span
							class="T35">, </span><span>m</span><span>en</span><span>s
							</span><span>(AN)</span></p><p>CR
							<span>m</span><span>ien</span><span>,
							</span><span>men</span> (AN<span>)</span></p></td>
				<td><p>mien, men</p><p>miens, mens</p></td>
				<td><p><span>meie</span><span>, </span><span>moie</span><span> ;
							 </span><span>mieue</span><span>, </span><span>miue</span><span>
							(pic)</span></p></td>
				<td><p>meie, …</p></td>
				<td><p>mien</p></td>
			</tr>
			<tr>
				<td><p>2<span>e</span> pers.</p></td>
				<td><p>CS <span>tuens</span><span>, </span><span>tuns
							</span><span>(AN)</span><span>, toens</span><span>
							(O)</span></p><p><span>CR </span><span>tuen</span></p></td>
				<td><p>tuen, …</p><p>tuens,…</p></td>
				<td><p><span>toe, toue, teue, tue </span><span>(AN)</span><span>,
							…</span></p></td>
				<td><p>toes,…</p></td>
				<td><p>tuen</p><p>(renv. à ton4…)</p></td>
			</tr>
			<tr>
				<td><p>3<span>e</span> pers.</p></td>
				<td><p>CS <span>suens, suns, soens</span></p><p><span>CR
							</span><span>suen, sun, soen</span></p></td>
				<td><p>suen, …</p><p>suens,…</p></td>
				<td><p>soe, soue, seue,…</p></td>
				<td><p>soes,…</p></td>
				<td><p>suen</p></td>
			</tr>
</table>

### Possesseurs multiples

Certains grammairiens distinguent, et d'autres non, deux paradigmes séparés pour « article » et adjectif possessif. Les formes sont en tous cas assez largement communes… et TL ne fait pas de distinction de lemmes.

NB : il sera intéressant de voir, une fois l'étiquetage fini, si certains de nos manuscrits distinguent des formes selon les emplois. 

<table border="0" cellspacing="0" cellpadding="0">
			<colgroup>
				<col width="69" />
				<col width="184" />
				<col width="118" />
				<col width="157" />
				<col width="114" />
				<col width="127" />
			</colgroup>
			<tr>
				<td><p> </p></td>
				<td colspan="2"><p>Masc.</p></td>
				<td colspan="2"><p>Fém.</p></td>
				<td><p>Lemme <span>TL</span></p></td>
			</tr>
			<tr>
				<td><p> </p></td>
				<td><p>Sg.</p></td>
				<td><p>Pl.</p></td>
				<td><p>Sg.</p></td>
				<td><p>Pl.</p></td>
				<td><p> </p></td>
			</tr>
			<tr>
				<td><p>1<span>re</span> pers.</p></td>
				<td><p>CS <span>nostre(s)</span><span>, </span><span>nos</span><span>
							(pic.)</span></p><p>CR <span>nostre, no</span><span>
					(pic.)</span></p></td>
				<td><p>nostre, no<span> (pic.)</span></p><p>noz, nos<span> (dt
							pic.)</span><span>1</span></p></td>
				<td><p><span>nostre ;</span><span> </span><span>no, noe</span><span>
							(pic.)</span></p></td>
				<td><p>noz, nos ; nos, noes <span>(pic.)</span><span>1</span></p></td>
				<td><p>nostre</p></td>
			</tr>
			<tr>
				<td><p>2<span>e</span> pers.</p></td>
				<td><p>CS<span> </span><span>vostre</span><span
							>(</span><span>s</span><span>), </span><span>vos</span><span>
							(pic.)</span></p><p><span>C</span>R <span
							>vostre</span><span>, </span><span>vo</span><span>
					(pic.)</span></p></td>
				<td><p><span>vostre</span><span>, </span><span>vo</span><span>
							(pic.)</span></p><p><span>v</span>oz, <span>v</span>os<span>
							(dt pic.)</span><span>1</span></p></td>
				<td><p><span>vostre </span><span>; </span><span>vo, voe</span><span>
							(pic.)</span></p></td>
				<td><p>voz<span>, </span>vos <span>; vos, voes (pic.)</span><span>1</span></p></td>
				<td><p>vostre</p></td>
			</tr>
			<tr>
				<td><p>3<span>e</span> pers.</p></td>
				<td colspan="4"><p>lor, lour, leur, lur<span> (AN)</span></p></td>
				<td><p>lor2</p><p>ne pas confondre avec lor &gt;&gt; il, pron. pers.</p></td>
			</tr>
		</table>

1 : G. Hasenohr distingue des formes nostres, vostres caractéristiques du masc. CR pl. et fém. pl. de l'adj. poss.

N.B. : il existe un neutre de l'adj. poss., équivalent au CR masculin (ex. _Tout ert vostre aprés sa fin_).


# Lemmes absents de Tobler-Lommatzsch et ajoutés

Se rapporter à la section des référentiels sur ce wiki.

# Remarques diverses

Selon la norme Cattex, les participes présents doivent être indiqués en tant que tels dans MS, sauf certaines exceptions, explicitées dans le manuel, pour lesquelles l'écart avec le verbe justifie de les étiqueter en adj en MS (et toujours VERppa en M).

Comment traiter le cas des locutions adverbiales, du type « en haut » ?

Distinguer `apert` VERppe de `aparoir` (<APERIRE), ouverte, claire, évidente, de `apert` ADJqua (<APERTUS/EXPERTUS), agile, vif, rapide.
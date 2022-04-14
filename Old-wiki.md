``Welcome to the dynamico-giant wiki!

## pour debugger
régler `info_level` à `100` dans le fichier `iodef.xml`

## pourquoi diurnal=.false.
le temps radiatif est beaucoup plus long sur les géantes

## comment changer la fréquence d'appel à la physique?
il faut changer à *deux endroits* en réglant la même valeur
- dans run_icosa.def, changer itau_physics
- dans run.def, changer iphysiq
ces paramètres sont exprimés en pas de temps dynamique. 
pour appeler la physique à chaque pas de temps dynamique, régler ces paramètres à 1

## comment changer la résolution
[voir lien ici](https://github.com/aymeric-spiga/dynamico-giant/commit/f39e3b651c19cefb26da72ab77933520ff8f27f5)

## comment choisir le nombre de processeurs pour la résolution
voir commentaires sur run_icosa.def

```
###########################################
## There must be less MPIxOpenMP processes than the 10 x nsplit_i x nsplit_j tiles
## typically for pure MPI runs, let nproc = 10 x nsplit_i x nsplit_j
## it is better to have nbp/split >~ 10
###########################################
#### 40 noeuds de 24 processeurs = 960 procs
nsplit_i=12
nsplit_j=8
```

Ehouarn: 
_Une règle à suivre est de ne pas faire des tuiles "trop petites" et donc de garder nbsplit_i et nbsplit_j tels que nbp/nbsplit >=10-15 (plutôt 15). Car il y a des calculs "redondants" faits sur les bords du domaine. Or si ton domaine est 10*10, le bord du domaine c'est 38% du domaine (38 points sur le bord pour 100 points en tout) alors que si ton domaine est 15*15, le bord du domaine n'est plus que 56/(15*15) = 25.7%. 56=2*15+2*13 (pour ne pas compter 2 fois les coins). On voudrait du coup des domaine les plus grand possible, clairement, mais il faut aussi voir que chaque domaine c'est nbp*nbp colonnes à résoudre sur ce même proc... Et c'est là ou il faut expérimenter un peu pour trouver l'optimum entre le nombre total de proc à employer et le gain effectif (temps total "facturé" au vu du nombre de procs monopolisés pour une simu donnée)._

_Pour les noeuds, il faut tenir compte qu'un noeud sur Occigen, c'est 24 (ou 28) procs. Disons 24. Quand on demande N procs, le système te donne M noeuds, soit M*24 procs (les noeuds ne sont pas partagés avec d'autres applications). Et bien sûr on te facturera ces M noeuds, même si tu n'utilises pas tous les procs. Donc il faut s'efforcer de tomber juste et demander un multiple de 24 procs. Même raisonement si tu demandes à utiliser des noeuds de 28 procs._ 

## comment changer la rotation?
dans saturn_const.def, changer le taux de rotation
jamais testé avec 0, mais pourrait créer des problèmes (ex: beta)
*vérifier que omega dans saturn_const.def n'intervient pas dans la physique LMDZ.GENERIC/libf/phystd/*

## la dissipation c'est où?
laplacien itéré: hyperviscosity
- tau_graddiv,tau_gradrot,tau_divgrad: periode (plus c'est petit, plus la dissipation est efficace)
- nitergdiv,nitergrot,niterdivgrad: ordre du laplacien (plus c'est grand, plus on dissipe sélectivement les petites échelles)

## comment changer la grille cible du remapping on-the-fly
dans context_lmdz_physics.xml changer les paramètres ni_glo et nj_glo
par exemple pour remapper sur du lat/lon à 360 pts en latitude et 720 pts en longitude (0.5°)
<domain id="dom_regular" ni_glo="720" nj_glo="360" type="rectilinear">

## Forcer XIOS à écrire tous les ....
Il faut utiliser l'attribut (ici par ex pour forcer l'écriture tous les ts (==time step) ; d'autres délais doivent être possible):
```sync_freq="1ts"```
dans le ```<file id=... .... >``` concerné. 

## comment changer le bottom du modele
* refaire tourner le 1D
    - changer la pression ``psurf`` dans rcm1d.def
    - changer ``ichoice=1`` et changer ``tref`` (ex: 10b: 330K)
* refaire tourner le 3D (avec makestart) en changeant ``preff`` dans ``saturn_const.def``
   
## comment changer la fréquence de sortie des Xhistins.nc
les commandes XIOS sont appelées depuis la physique (dans la config présente)
dans context_lmdz_physics.xml il suffit de changer output_freq
*attention* ts se comprend comme le pas de temps physique
(voir donc dans run_icosa.def les paramètres dt et itau_physics pour le connaître)
par exemple, pour des sorties tous les 20 jours Saturne 
```xml
<file id="histins"
      name="Xhistins"
      output_freq="40ts"
      type="one_file"
      enabled=".true.">
```

## pas de radiatif et perturbations
* faire descendre le modèle
* modifier le code pour perturbations vitesse et pas température
* compiler (voir README.md)
* changer dans callphys.def (dans saturn/makestart)
```
surfalbedo = 1.0
surfemis = 0.0
```
* changer dans callphys.def (dans saturn **et** saturn/makestart)
```
corrk      = .false.
enertest  = .true.
randompert = 1
```
* voir si on garde le flux interne ou non (```intheat```)
* refaire les états initiaux (dans makestart)
* faire un run court pour voir sur les spectres l'injection d'Ek

## comment comparer deux fichiers? file1.nc file2.nc
ncdiff file1.nc file2.nc output.nc

## comment coller plusieurs fichiers file1.nc file2.nc file3.nc
ncrcat file1.nc file2.nc file3.nc output.nc
avec juste la vitesse u et v
ncrcat -v u -v v file1.nc file2.nc file3.nc output.nc
avec tous les fichiers fileXXX.nc disponibles
ncrcat file*.nc output.nc

## comment tracer les champs et divers diagnostics en moyenne zonale?
* mettre à jour planetoplot et planets
* utiliser precast.py dans planetoplot/examples/ppclass_additional/dynanalysis 
* changer les options au début (il y a des exemples), exemple pour Saturne 
```python
fileAP="Xhistins_42.nc"
p_upper,p_lower,nlev = 4.0e2,2.5e5,40
targetp1d = np.logspace(np.log10(p_lower),np.log10(p_upper),nlev)
myp = planets.Saturn
day_per_year = 24430.
short = False
includels = False
charx = "0,360"
ispressure = False
vartemp = "temperature"
outfile = "precast.nc"
nopole = True
```
* Il faut que apbp.txt soit présent !
* le résultat se trouve dans le fichier indiqué dans outfile

## bilan de moment cinétique

dans run_icosa.def
```
check_conservation = detailed 
itau_check_conserv = 160
```

le itau_check_conserv est comme itau_physics pour que la contribution de la physique à AAM ne soit pas nulle. de plus il est coûteux d'appeler les diagnostics trop souvent.

S. Lebonnois, C. Covey, A. Grossman, H. Parish, G. Schubert, R. Walterscheid, P. Lauritzen, and C. Jablonowski. Angular momentum budget in General Circulation Models of superrotating atmospheres: A critical diagnostic. Journal of Geophysical Research (Planets), 117:E12004, 2012.

P. H. Lauritzen, J. T. Bacmeister, T. Dubos, S. Lebonnois, and M. A. Taylor. Held-Suarez simulations with the Community Atmosphere Model Spectral Element (CAM-SE) dynamical core: A global axial angular momentum analysis using Eulerian and floating Lagrangian vertical coordinates. Journal of Advances in Modeling Earth Systems, 6:129-140, 2014.

## XIOS server ou client

1) XIOS client `use_server=False`
Broadwell 24 processeurs sur 28

2) XIOS server `use_server=true`
Broadwell 24 processurs sur 28 + 4 processeurs pour XIOS

cas 1 est 3 min plus lent que cas 2 -- sur 2h20...!
parce qu'on fait peu de sorties

## Optimisation

1. 40 noeuds au lieu de 50 noeuds, même temps de calcul...! Testé dans la branche https://github.com/aymeric-spiga/dynamico-giant/tree/work_61levels

2. `sync_freq=40ts` (ou multiple de, si 40ts est la fréquence d'écriture) dans context_lmdz_physics.xml doit être inclus sinon il n'est pas réglé et XIOS transfère tout à la fin du run ce qui prend du temps (et peut occasionner des problèmes de mémoire)

## Versions fonctionnelles de dynamico-giant

### Jupiter
- XIOS revision 1583  
- ICOSAGCM revision 756  
- IOIPSL revision 339  
- FCM_V1.2 revision 12  
- Physics revision 2228 (LMDZ.COMMON, LMDZ.GENERIC, ICOSA_LMDZ, ARCH) 

but check Physics version 2142 and 2180

### Saturne (référence Spiga 2020, à vérifier)
- DYNAMICO --> Revision: 756
- PHYSICS --> Revision: 2005
- XIOS --> Revision: 1583
- IOIPSL --> Revision: 310?

### Saturne (simulation de référence sur 61 niveaux, Bardet et al. Icarus 2021) 
- XIOS revision 1583  
- ICOSAGCM revision 765  
- IOIPSL revision 310  
- FCM_V1.2 revision 12  
- Physics revision 2005 (LMDZ.COMMON, LMDZ.GENERIC, ICOSA_LMDZ, ARCH) 

### Saturne (simulation avec la GWD paramétrisation sur 61 niveaux, chapitre 6 PhD Bardet) 
- XIOS revision 1583  
- ICOSAGCM revision 765  
- IOIPSL revision 310  
- FCM_V1.2 revision 12  
- Physics revision 2213 (LMDZ.COMMON, LMDZ.GENERIC, ICOSA_LMDZ, ARCH)  

### Saturne (simulation sur 96 niveaux, Bardet et al. Nature Astronomy 2022) 
- XIOS revision 1583  
- ICOSAGCM revision 765  
- IOIPSL revision 431  
- FCM_V1.2 revision 12  
- Physics revision 2305 (LMDZ.COMMON, LMDZ.GENERIC, ICOSA_LMDZ, ARCH)

### Saturne (simulation avec la GWD paramétrisation sur 96 niveaux, chapitre 6 PhD Bardet) 
- XIOS revision 1583  
- ICOSAGCM revision 765  
- IOIPSL revision 431  
- FCM_V1.2 revision 12  
- Physics revision 2403 (LMDZ.COMMON, LMDZ.GENERIC, ICOSA_LMDZ, ARCH)  

### Uranus & Neptune (old version) 
- XIOS revision 1944 
- ICOSAGCM revision 765
- IOIPSL revision 431
- FCM_V1.2 revision 12  
- Physics revision 2413 (LMDZ.COMMON, LMDZ.GENERIC, ICOSA_LMDZ, ARCH) 

### Uranus & Neptune (new version) 
- XIOS revision 2203
- ICOSAGCM revision (20/08/2021)
- IOIPSL revision 450
- FCM_V1.2 revision 12  
- Physics revision 2555 (LMDZ.COMMON, LMDZ.GENERIC, ICOSA_LMDZ, ARCH) 

works on 03/03/2022 for all HEAD

## Les fichiers d'architecture (Installation sur un nouveau cluster)
En pratique LMDZ.COMMON, ICOSA_LMDZ et IOIPSL peuvent utiliser exactement le même fichier arch.fcm ; mais celui pour ICOSAGCM est légèrement différent (les %FPP_DEF diffèrent, peut-être aussi le %FPP). 

make_icosa_lmdz doit être lancé avec -arch_path ../ARCH puisque les arch.env et arch.path communs se trouvent dans ../ARCH (l'option -arch_path ne concerne d'ailleurs que les fichiers arch.env et arch.path; le fichier arch.fcm recherché sera toujours celui dans le "arch" de chacun des modèles. Donc il faut bien mettre pour chacun des quatre modèles (LMDZ.COMMON, ICOSA_LMDZ,IOIPSL et ICOSAGCM) le arch.fcm dans le sous-dossier arch/ du modèle correspondant. 

XIOS est écrit en C++, et pas en Fortran. Le fichier arch.fcm correspondant est donc nécessairement différent de celui des quatre autres modèles. Pour créér ce arch.fcm, prendre exemple sur les fichiers .fcm déjà présent dans XIOS/arch/, avec une architecture similaire à celle du nouveau cluster. En particulier, il faut utiliser des versions de gcc/gfortran > 6+.
Il faut absolument avoir une bibliothèque HDF5 compilée en parallèle, ainsi que netcdf-C et netcdf-fortran (et peut être aussi netcdf-Cxx) compilé en parallèle. Sans ça, il sera peut-être possible de compiler le modèle, mais pas de lancer une simulation en utilisant XIOS.



## Commencer une nouvelle simulation en utilisant le schéma des panaches thermiques
1) Comme pour toutes nouvelles simulations, il faut commencer par un run 1D de plusieurs décennies permettant d'obtenir un profil de température (`temp_profile.txt`) et les coefficients ap et bp (`apbp.txt`) en équilibre radiatif-convectif pour la planète que l'on étudie. Ce run 1D s'effectue dans les dossiers jupiter1d, saturn1d, neptune1d et/ou uranus1d, avec ces options pour le callphys.def : 
  
  callrad = true
  calladj = true
tous les autres mots clés à false (y compris `calltherm`). 

2) Faire un "makestart" run : permet d'obtenir les fichiers restart à partir du profil de température initial. 
Il s'agit du run dont l'état initial est le profil de température créé par run 1D (`temp_profile.txt` est appliquer à chaque point de grille horizontale du modèle). L'état initial est ainsi une planète isotherme horizontalement mais qui varie verticalement. 
Pour ce run, aucun traceur ne va être utilisé dans le modèle. Néanmoins, il faut renseigner au modèle le nombre de traceurs que nous souhaitons utiliser avec le schéma des panaches thermiques afin qu'il puisse créer la dimension nq et le champ q dans les fichiers `restart_icosa.nc` et `restartfi.nc`. 
dans **callphys.def** : 

                  traceur = true
dans **run_icosa.def** : `nqtot = 2` (par exemple, h2o_vap et h2o_ice)
dans **traceur.def** : 
                   
                   2
                   h2o_vap
                   h2o_ice

3) Ajout des quantités pour chaque traceur.
Ici, nous ajoutons les profils pour chacun des traceurs dans les fichiers `restart_icosa.nc` et `restartfi.nc` "à la main" en utilisant le programme python `/processing_codes/tracer_settings.py` pour obtenir des fichiers restart avec la bonne abondance d'eau dans le cas présent. 

4) Commencer la simulation :
Il ne reste plus qu'à lancer la simulation 3D avec les nouveaux fichiers restart et les réglages suivant : 
dans **callphys.def** :

                    traceur = true
                    calltherm = true
                    # thermal plume model options:
                    divmpl = true
                    r_aspect_thermals = 2.0
                    tau_thermals      = 0.0
                    betalpha          = 0.9
                    afact             = 0.7
                    fact_epsilon      = 2.e-4
                    alpha_max         = 0.7
                    fomass_max        = 0.5
                    pres_limit        = 2.e5
                    water             = true
                    watercond         = true
                    waterain          = true
                    evap_prec         = true

dans **run_icosa.def** : `nqtot = 2`
dans **traceur.def** :

                   2
                   h2o_vap
                   h2o_ice
   
Enfin, ajouter la déclaration et l'écriture des variables relatives à l'utilisation du schéma des thermiques (`h2o_vap`, `h2o_ice`, `w_plm`) dans les fichiers XML de la physique.
 


## Erreur en début de run, SEGMENTATION FAULT dans la routine `advect.f90` (ICOSAGCM/ppsrc/transport) au niveau de l'appel à `cross_product2`.

La routine `cross_product2` effectue des produits vectoriels. Cette erreur vient du fait qu'en essayant de faire des optimisations de calcul, le compilateur se prend "les pieds dans le tapis" et ne sait plus faire le produit vectoriel. 
Pour empêcher le compilateur de faire des optimisations trop poussées, il faut ajouter l'option `-fp-model strict` au niveau du mot-clé `%BASE_FFLAGS` dans tous les fichiers `.fcm` du modèle (LMDZ.COMMON / ICOSAGCM / ICOSA_LMDZ) 

## Branche master version du 04/04/2022 dans le dossier Jupiter 
La version actuelle des fichiers de réglage dans le dossier Jupiter sont réglés pour utiliser des traceurs. 
Si vous souhaiter utiliser le modèle sans traceur, il vous faut modifier les fichiers suivants : 

run_icosa.def

            nqtot = 0

traceur.def

            0

context_dynamico.xml (ligne 125)

             <field id="q_start" name="q"  grid_ref="grid_q_start" prec="8"/>   


## PROFILING with DYNAMICO-Giant: 
`-pg`: Generate extra code to write profile information suitable for analysis program `gprof`. You must use this option when compiling the sources files you want data about and you must **also use it when linking**.
1. For DYNAMICO-Giant: in the arch.fcm file of each part of the model (ICOSAGCM, ICOSA_LMDZ, LMDZ.COMMON and XIOS), you have to add the option `-pg` to `%PROD_FFLAGS` and `%BASE_LD`
2. Compile as usual 
3. Execute your code as usual
4. Run `gprof` tool: 

        gprof icosa_lmdz.exe goon.out > analysis.txt

 
On prendra comme exemple, la page de gestion des envois/transmissions

# Introduction
Dans la base de données du projet, il existe deux tables : la table envoyer et transmettre.

__Transmettre__ : Il s'agit de l'opération de __transmission__ du colis d'un PLR à un autre PLR

__Envoyer__ : Il s'agit de l'opération d'__envoi__ du colis d'un PLR à un PLD ou inversement

## Quel est le but de cette page ?
Le but de cette page est de permettre à l'opérateur de saisir un __envoi__ ou une __transmission__ de colis.

Elle devra comporter un bouton "radio" afin de choisir entre l'envoi et la transmission, et permettre de saisir toutes les données utiles.

# Prérequis

## Quelles sont les données utiles ?
Reprenons le code des classes SEND (__envoyer__) et TRANSMIT (__transmettre__) : 

Code de TRANSMIT : 
```py
class Transmit(Base):
    """
    @Entity
    This is the entity class responsible parcel transmission between two PLRs
    The tablename is "transmettre"
    """
    __tablename__ = 'transmetre'
    plr = Column('id_plr', ForeignKey('plr.id_plr'), primary_key=True)
    dest_plr = Column('plr_id_plr', ForeignKey('plr.id_plr'), primary_key=True)
    parcel = Column('id_colis', ForeignKey('colis.id_colis'), primary_key=True)
    send_date = Column('plr_date_envoi', Date)
    reception_date = Column('plr_date_reception', Date)
```
Données de TRANSMIT : 
- plr = Entier (PLR de source)
- dest_plr = Entier (PLR de destination)
- parcel = Chaîne (référence de colis, à transformer en ID colis avant l'ajout de la __transmission__)
- send_date = Date (Date d'aujourd'hui, ne pas saisir manuellement)
- reception_date = Date (Date de réception, à ne pas saisir pour lors de l'enregistrement d'une __transmission__)

Code de SEND : 
```py
class Send(Base):
    """
    @Entity
    This is the entity class responsible for the middle step of the parcel trip.
    The tablename is "envoyer"
    """
    __tablename__ = 'envoyer'
    parcel = Column('id_colis', ForeignKey('colis.id_colis'), primary_key=True)
    pld = Column('id_pld', ForeignKey('pld.id_pld'), primary_key=True)
    plr = Column('id_plr', ForeignKey('pld.id_plr'), primary_key=True)
    send_date = Column('date_envoi', Date)
    reception_date = Column('date_reception', Date)
    pld_to_plr = Column('pld_to_plr', Boolean)
```
Données de SEND : 
- parcel = Chaîne (référence de colis, à transformer en ID colis avant l'ajout de l'__envoi__)
- pld = Entier (ID de PLD)
- plr = Entier (ID de PLR)
- send_date (Date d'envoi, celle de jour de la saisie, à saisir automatiquement)
- reception_date (à ne pas saisir maintenant = mettre timestamp(0))
- pld_to_plr = Booléen (Vrai si PLD = source, faux si PLD = destination)

## Comment créer un formulaire ?
Prenons un formulaire déjà fait comme exemple : 

```py
class ParcelRegisterForm(FlaskForm): # Classe du formulaire, hérite de FlaskForm
    type_radio = RadioField('type', [InputRequired()], choices=[
        ('documents', 'Documents'),
        ('goods', 'Marchandises'),
    ], render_kw={'id': 'register_radio'}) # Un bouton radio avec deux choix, dans un tableau contenant des 2-uples (valeur retournée, valeur d'affichage)
    supplier_id_field = StringField('supplier_id', [InputRequired()]) # Un champ texte, premier argument = nom, second argument = Conditions
    customer_id_field = StringField('customer_id', [InputRequired()]) # ... de validation (InputRequired() = Valeur non null)
    pld_id_field = StringField('pld_id', [InputRequired()])
    submit = SubmitField('Envoyer !') # Bouton de validation
```

## Comment intégrer le formulaire dans le code de l'application ?
Prenons le code d'une route déjà faite (route de la page d'accueil) : 
```py
@app.route('/')
def index():
    return render_template('pages/t_index.html', login_form=SimpleLoginForm(), tracking_form=SimpleTrackingForm(),
                           preregister_form=PreRegisterForm())
```
__Explication__ : Dans les paramètres du render_template, nous passons d'abord un argument qui indique le chemin vers le fichier template, puis nous passons le formulaire de connexion (LoginForm()) qui est obligatoire. Les arguments d'après sont spécifiques à la page, là par exemple, il s'agit du formulaire de suivi simple, et du formulaire de devis. Dans notre cas, il faudra fournir le formulaire de Login, et le formulaire que nous venons de créer.

## Intégrer le formulaire dans la page : 
Prenons un exemple de page avec formulaire : 
```html
<form action="/login" method="post" class="w-3/4 bg-yellow-600 rounded-full p-3">
    {{ login_form.hidden_tag() }} <!--- Balise obligatoire pour l'envoi du formulaire ->
    <div class="flex flex-row justify-end items-end space-x-10">
        <div class="">
            <label class="">
                <span class="icon-user text-white text-2xl"></span>
                {{ login_form.uname_field(class_='rounded-full outline-none py-1 px-2') }} <!--- Un champ du formulaire avec sa classe ->
            </label>
        </div>
        [...]
```
Pour notre page, nous prendrons comme base : 
[t_parcel_register.py](https://github.com/Alestrio/AmazRT/blob/general-dev/application/templates/pages/t_parcel_register.html)

# La logique
Un fois ce formulaire envoyé, les données doivent être traitées, et ce en utilisant différents concepts mis en place dans l'application.

## Les entités : 
Les entités sont l'interface entre une table de la base de données, et l'application. Ce sont des objets reprenant la même topologie que les tables de la base de données. Ce sont aussi des objets, instanciables. Ces classes se trouvent dans le package application.data.entities.*

Prenons par exemple, l'entitée PARCEL (__colis__) :
```py
#  AmazRT  -  Parcel Management System
#  First semester Technical Degree project
#    Copyright  (c) 2021 - 2022
#   - Meryem KAYA @MeryemKy
#   - Alexis LEBEL @Alestrio
#   - Malo LEGRAND @HoesMaaad
from sqlalchemy import Column, Integer, VARCHAR, ForeignKey

from application.data.base import Base


class Parcel(Base):
    """
    @Entity
    This is the entity class responsible for Parcel data management.
    The tablename is "colis"
    """
    __tablename__ = 'colis'
    id_parcel = Column('id_colis', Integer, primary_key=True)
    ref = Column('ref_colis', VARCHAR(30))
    type = Column('type_colis', VARCHAR(20))
    id_customer = Column('id_client', Integer, ForeignKey('client.id_client'))
    id_supplier = Column('id_fournisseur', Integer, ForeignKey('fournisseur.id_fournisseur'))

    def __init__(self,
                 ref, ptype, id_customer=None, id_supplier=None):
        self.ref = ref
        self.type = ptype
        self.id_supplier = id_supplier
        self.id_customer = id_customer

    def asDict(self):
        return {
            "ref": self.ref,
            "type": self.type
        }
``` 

La fonction `__init__(..)` est le constructeur de l'objet. Pour l'instancier (littéralement en créer une instance) on peut utiliser son constructeur tel que suivant : 
```py
        datadict = {
            "type": data['type_radio'],
            "supplier_id": data['supplier_id_field'],
            "customer_id": data['customer_id_field'],
            "ref": rand_ref,
            "pld_id": data['pld_id_field']
        }

        parcel = Parcel(datadict['ref'], datadict['type'], datadict['customer_id'], datadict['supplier_id'])
```

Un fois instanciée, une entitée peut être ajoutée dans la base de données en utilisant la __session__, se trouvant dans le package application.data.base .

Exemple : 
```py
from application.data.base import session

parcel = Parcel(datadict['ref'], datadict['type'], datadict['customer_id'], datadict['supplier_id'])
session.add(parcel)
session.commit()
```

## Récupérer les données du formulaire : 
Pour récupérer les données du formulaire, on utilise : 
```py
data = request.form
```

On peut ensuite récupérer les différentes valeurs en utilisant `data` comme un dictionnaire : 
```py
datadict = {
    "type": data['type_radio'],
    "supplier_id": data['supplier_id_field'],
    "customer_id": data['customer_id_field'],
    "ref": rand_ref,
    "pld_id": data['pld_id_field']
}
```

## Restreindre l'accès à un type d'utilisateur : 
Pour restreindre l'accès à un type d'utilisateur (Opérateur, Client, Fournisseur), il suffit d'utiliser la méthode Python `isinstance(..)`.

Exemple :
```py
if isinstance(current_user, Operator):
```
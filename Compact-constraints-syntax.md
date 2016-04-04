# Constraints in the compact notation

#### Regular Expression 

    'constraint' : [
         ('latitude','regex','[0-8]?[0-9]')
    ]

##### Compact syntax

    'latitude': {'regex': '[0-8]?[0-9]'}

#### Closed Enumerations

    'constraints':[
        ('property-name', 'enum-extensibilty', False)
    ]

##### Compact syntax

    'property-name': {'enum-extensibilty': False}

#### Cardinality 

    'constraints':[
         ('property-name', 'cardinality', '0.0')
    ]

     'constraints':[
         ('property-name', 'cardinality', '1.N')
     ]

##### Conpact syntax

    'property-name': {'cardinality': '0.0'}

    'property-name': {'cardinality': '1.N'}

#### Constant Value

    'constraints':[
        ('name','constant', 'Cloud Physics')
    ]

##### Compact syntax

    'name': {'constant': 'Cloud Physics'}

This constraint is a common case and has an equivalent, even more compact notation:

    'name: 'Cloud Physics'

When the parent property can have multiple values as in this case:

    'properties':[
        ('processes','science.process','0.N','The set of simulated processes') 
     ] 

the situation is more complicated, since we might either want to fix the list of possible values, or we might still want it to be extensible. These two options are supported with the following alternate constraint declarations:

    'constraints':[
        ('process','constant', ['cmip6.clouds','cmip6.radiation'])
    ]

**or in the compact syntax:** *tbd*
 
(the default is that these are extensible), but if not 

    'constraints':[
        ('process','constant', ['cmip6.clouds','cmip6.radiation'], 'extensibility', False)
    ]

**or in the compact syntax:** *tbd*

(NB: In this example `cmip6.clouds` and `cmip6.radiation` would have to be `cmip6` extension subclasses of `science.process` declared and defined elsewhere.)

These last two examples could be dealt with by additional constraints on cardinality, but that seems clumsy!

#### Multiple constraints

In the compact syntax, multiple constriants on the same property are handled by multiple dictionary keys:

    'latitude': {'cardinality': '1.1',
                 'regex': '[0-8]?[0-9]'}

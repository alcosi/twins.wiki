**Data level**. Each table has a certain level of data that it can store
* `system` - In the system level table you need to enter data without which the Twins application cannot work. This data is inserted into tables when they are created and always exists (for example: basic twin classes of User and Business account)
* `domain` - Domain level tables contain data that is necessary for the operation of a specific application on a Twins project, for example elpmee. The data represents the structure and logic of the project, building relationships between entities (for example: users of groups)
* `operational` - Data for operational level tables are specific application objects that are children of the domain level (for example: users)
* Some tables may contain different levels of data, for example `twins_class` and `system` and `domain`. 

## Domains and business accounts
### [[business_account|#business_account]]
data level: `domain`
directory of companies / legal entities. For example, BuildThemUp or Zaha Hadid Architect
* id
* name
* [owner_user_group_id](#owner_user_group) - a group that includes business account owners. they have the highest rights
* created_at

### [[business_account_user|#business_account_user]]
data level: `domain`

employees of this business account (mapping is required to form the assigner list)
* id
* [business_account_id](#business_account)
* [user_id](#user)
* created_at

### [[domain|#domain]]
data level: `domain`

some kind of class area for different domain names, where we will integrate our application
* id
* key `elpmee, ext_jira, alcosi`
* [business_account_initiator_featurer_id](#featurer) - a **featurer** that runs when a new business account is created or when an existing account is connected to a domain
* business_account_initiator_params
* [token_handler_featurer_id](#featurer) - a **featurer** that handles AuthTokens from API requests and validates it
* token_handler_params
* [user_group_manager_featurer_id](#featurer) - a **featurer** that manage user add/delete requests in domain
* user_group_manager_params
* [permission_schema_id](#permission_schema) - global domain permission schema. Will be used for out-of-business-account requests 
* [twinflow_schema_id](#twinflow_schema) - global domain twinflow schema. Will be used for out-of-business-account requests 
* [twin_class_schema_id](#twin_class_schema) - global domain twin_class schema. Will be used for out-of-business-account requests
* [business_account_template_twin_id](#twin) - a template that will be used when creating new business accounts. Within this created template (twin), you can create unique fields in (twin_class_field) that take into account only this business account
* created_at
* description


### [[domain_business_account|#domain_business_account]]
data level: `operational`

one business account (legal person) can be connected to different domains (although, most likely, domains will be separated into different database instances for security)
* id
* [domain_id](#domain)
* [business_account_id](#business_account)
* [permission_schema_id](#permission_schema) - Permission schema inside business account. For example, the right to create a twin class 'project'
* [twinflow_schema_id](#twinflow_schema) - Twinflow schema inside business account
* [twin_class_schema_id](#twin_class_schema) - TwinClass schema inside business account
* created_at
* [default_i18n_locale_id](#i18n_locale) - Default locale (example: 'en')

### [[domain_user|#domain_user]]
data level: `operational`

mapping users of this domain. Also, these users can log into a business account that is located on the domain
* id
* [domain_id](#domain)
* [user_id](#user)
* created_at
* [i18n_locale_id](#i18n_locale) - Locale (example: 'en')

### [[user|#user]]
data level: `operational`

only basic information. Detailed user profile is handeled by exteral user managment service. There are a lot of FK on this table, so it's better not to delete rows from it, but just mask name, email and avatar with some stub values
* id
* name
* email
* avatar
* created_at

### [[user_group|#user_group]]
data level: `domain`,(`system`,`operational` can be some templates) 

allows you to configure personal groups for the selected account type `businessAccountScopeBusinessAccountManage`, `domainScopeDomainManage` and `domainScopeBusinessAccountManage` on the domain and add a user to them
* id
* [domain_id](#domain)
* [business_account_id](#business_account) - null, if the domain level group
* name
* [user_group_type_id](#user_group_type)
* description

### [[user_group_map|#user_group_map]]
data level: `operational`

user's attitude to business account and group type
* id
* [user_group_id](#user_group)
* [business_account_id](#business_account)
* [user_id](#user)
* added_at
* [added_by_user_id](#user)

### [[user_group_type|#user_group_type]]
data level: `system`

list of group types for users
* id
* name
* [slugger_featurer_id](#featurer) - a **featurer** that checks current group db config and manages user entering/exiting
* slugger_params

### [[user_status|#user_status]]
data level: `system`

default status options that a user can have. By default is `active`
* id `active`, `deleted`, `blocked`

## Twin core

### [[twin|#twin]]
data level: `operational`, (`domain`/`system` can be some templates)

all objects that can be created in different entities of the `twin_class` table
* id
* [twin_class_id](#twin_class)
* [head_twin_id](#twin)
* external_id
* [twin_status_id](#twin_status)
* name
* description
* [created_by_user_id](#user)
* [assigner_user_id](#user)
* created_at
* [owner_business_account_id](#business_account) - if twin_class owner is domainBusinessAccount field will be filled with business account id, otherwise it will be null
* [owner_user_id](#user) - if twin_class owner is domainUser field will be filled with user id, otherwise it will be null
* [view_permission_id](#permission) - This field helps to set extra permission, needed to view twin 
* [permission_schema_space_id](#twin) - Link to twin, which manages permissions (and it is upper in hierarchy)
* [twinflow_schema_space_id](#twin) - Link to twin, which manages twinflow (and it is upper in hierarchy)
* [twin_class_schema_space_id](#twin) - Link to twin, which manages twin-class schema (and it is upper in hierarchy)
* [alias_space_id](#twin) - Link to twin, which manages alias (and it is upper in hierarchy)



### [[twin_attachment|#twin_attachment]]
data level: `operational`,(`domain`/`system` can be some templates)

various files that can be used by a twin object (pictures, documentation, etc.)
* id
* [twin_id](#twin)
* [twinflow_transition_transition_id](#twinflow_transition) - if the attachment was added during the transition
* storage_link
* [view_permission_id](#permission) - if you need permission to edit
* [created_by_user_id](#user)
* created_at
* external_id
* title
* description
* twin_comment_id
* twin_class_field_id

### [[twin_business_account_alias|#twin_business_account_alias]]
data level: `operational`

aliases to identify twins inside business account. A twin's key may change when it is moved to another class. Or an additional identifier may appear when linking a twin to space. Alias ​​is unique within a business_account. For example, TOOL-12, SPRINT-134
* id
* [business_account_id](#business_account) - UNIQ
* [twin_id](#twin)
* alias - UNIQ
* created_at

### [[twin_business_account_alias_counter|#twin_business_account_alias_counter]]
data level: `operational`

number of identical twin names in different business accounts
* id
* [twin_class_id](#twin_class)
* [business_account_id](#business_account) - different business accounts can have the same short names for their twins. Therefore, counters are maintained by class and business account. For example, one company may have a TOOL-34 (chainsaw) and a second company may have a TOOL-34 (hammer drill)
* alias_counter

### [[twin_class|#twin_class]]
data level: `domain`, (`system` can be some templates)

reference of twin classes. Created within the domain area. For example, for the elpmee domain, these will be: `PROJECT, TOOL, WORK, MATERIAL`
* id
* [domain_id](#domain)
* key - a unique key within the domain. Some logic in the UI part can be attached to it, so it should not change arbitrarily
* abstract - if true, then not twin of given class can be created. Abstract classes must be extended
* [head_twin_class_id](#twin_class) - link to head (parent) class. It should be used in case, when twins of some class can not exist without some parent twin. Example: Task and Sub-task
* [extends_twin_class_id](#twin_class) - link to extends class. All fields and links will be valid for current class. 
* [name_i18n_id](#i18n)
* [description_i18n_id](#i18n)
* logo
* [created_by_user_id](#user)
* created_at
* [twin_class_owner_type_id](#twin_class_owner_type) - each class can be owner either by domainUser, either by domainBusinessAccount
* domain_alias_counter - counter is used for generating twin alise on domain level
* [marker_data_list_id](#marker_data_list) - 
* [tag_data_list_id](#tag_data_list) - 
* permission_schema_space - if true then twins of current class can have own permission_schema and this schema will cover children twins
* twinflow_schema_space - if true then twins of current class can have own twinflow_schema and this schema will cover children twins
* twin_class_schema_space - if true then twins of current class can have own twin_class_schema and this schema will cover children twins
* alias_space - if true then twins of current class must have own alias key and this key  will be used to generate alias for children twins
* [view_permission_id](#permission) - This field helps to set extra permission, needed to view twins of given class 


### [[twin_class_child_map|#twin_class_child_map]]
data level: `official`

a table containing a mapping of the child twin_classes for each parent twin_class. For example `STORAGE` -> `PROJECT_STORAGE`
* [twin_class_id](#twin_class)
* [child_twin_class_id](#twin_class)

### [[twin_class_extends_map|#twin_class_extends_map]]
data level: `official`

a table containing a mapping of the twin_class extensions for each twin_class. For example `PROJECT_STORAGE` -> `STORAGE`
* [twin_class_id](#twin_class)
* [extends_twin_class_id](#twin_class)

### [[twin_class_field|#twin_class_field]]
data level: `domain`, (`system` can be some templates)

sets of fields that twins of giver class have
* id
* [twin_class_id](#twin_class)
* key
* [name_i18n_id](#i18n)
* [description_i18n_id](#i18n)
* [field_typer_featurer_id](#featurer) (textfield, textarea, datarange, timerange, datatimerange, sharedfield and other...)
* field_typer_params
* [view_permission_id](#permission) - if you need permission to view
* [edit_permission_id](#permission) - if you need permission to edit
* required

### [[twin_class_owner_type|#twin_class_owner_type]]
data level: `system`

a list of possible owners for each twin_class. For example `domainUser`, `domainBusinessAccount` and other
* id

### [[twin_class_schema|#twin_class_schema]] 
data level: `operational`

schemas for grouping class types. Allows you to limit the set of twin classes that can be created in the system or inside space
* id
* [domain_id](#domain)
* name
* description
* [created_by_user_id](#user)
* created_at

### [[twin_class_schema_map|#twin_class_schema_map]]
data level: `operational`

standard scheme for a specific class
* id
* [twin_class_schema_id](#twin_class_schema)
* [twin_class_id](#twin_class)

### [[twin_comment|#twin_comment]]
data level: `operational`

any comments that may add to the various twin
* id
* [twin_id](#twin)
* [created_by_user_id](#user)
* text
* created_at
* changed_at

### [[twin_domain_alias|#twin_domain_alias]]
data level: `domain`

aliases to identify twins inside domain. Alias ​​is unique within a domain.
* id
* [domain_id](#domain) - UNIQ
* [twin_id](#twin)
* alias - UNIQ
* created_at

### [[twin_field_simple|#twin_field_simple]]
data level: `operational`,(`domain`/`system` can be some templates)

field values ​​for the class
* id
* [twin_id](#twin)
* [twin_class_field_id](#twin_class_field)
* value

### [[twin_field_data_list|#twin_field_data_list]]
data level: `operational`,(`domain`/`system` can be some templates)

is a connecting table between the twin, twin_class_field and data_list_option
* id
* [twin_id](#twin)
* [twin_class_field_id](#twin_class_field)
* [data_list_option_id](#data_list_option)

### [[twin_field_user|#twin_field_user]]
data level: `operational`,(`domain`/`system` can be some templates)

custom fields in table
* id
* [twin_id](#twin)
* [twin_class_field_id](#twin_class_field)
* [user_id](#user)

### [[twin_link|#twin_link]]
data level: `operational`,(`domain`/`system` can be some templates)

* id
* [src_twin_id](#twin)
* [dst_twin_id](#twin)
* [link_id](#link)
* [created_by_user_id](#user)
* created_at

### [[twin_marker|#twin_marker]]
data level: `operational`,(`domain`/`system` can be some templates)

* id
* [twin_id](#twin)
* [marker_data_list_option_id](#data_list_option)
* created_at

### [[twin_role|#twin_role]]
data level: `domain`

* id - assignee, creator, watcher


### [[twin_status|#twin_status]]
data level: `domain`

* id
* [twins_class_id](#twins_class)
* [name_i18n_id](#i18n)
* [description_i18n_id](#i18n)
* logo
* color
* key

### [[twin_status_group|#twin_status_group]]
data level: `domain`

* id
* [domain_id](#domain)
* key
* name
* description

### [[twin_status_group_map|#twin_status_group_map]]
data level: `domain`

A status can belong to several groups at once. this will allow more flexible filtering of twins
* id
* [twin_status_id](#twin_status)
* [twin_status_group_id](#twin_status_group)

### [[twin_status_transition_trigger|#twin_status_transition_trigger]] 
data level: `domain`

* id
* [twin_status_id](#twin_status)
* [twin_status_transition_type_id](#twin_status_transition_type)
* order
* [transition_trigger_featurer_id](featurer)
* transition_trigger_params
* active

### [[twin_status_transition_type|#twin_status_transition_type]] 
data level: `domain`

* id

### [[twin_tag|#twin_tag]] 
data level: `operational`

* id
* [twin_id](#twin)
* [tag_data_list_option_id](#data_list_option)
* created_at

### [[twin_watcher|#twin_watcher]]
data level: `operational`

* id
* [twin_id](#twin)
* [watcher_user_id](#user)
* added_at

### [[twin_work|#twin_work]]
data level: `operational`

встроенный time-треккинг
* id
* [twin_id](#twin)
* logged_at
* [author_user_id](#user)
* minutes_spent

### [[link|#link]]
data level: `domain`

links between classes of twins
* id
* [domain_id](#domain)
* [src_twin_class_id](#twin_class) - the class from which the link is made
* [dst_twin_class_id](#twin_class) - the class to which the link is made
* [forward_name_i18n_id](#i18n) - the name of the relationship, when displayed in the source twin
* [backward_name_i18n_id](#i18n) - the name of the relationship, when displayed in the destination twin
* [link_type_id](#link_type)
* created_by_user_id
* created_at
* mandatory

### [[link_tree|#link_tree]]
data level: `domain`

directory of trees (hierarchies) of links. twin_class itself is not used to organize hierarchies, instead hierarchies of relationships between classes are used
* id
* [domain_id](#domain)
* name
* [root_twin_class_id](#twin_class) - the root class where the tree starts
* [create_by_user_id](#user)
* created_ad

### [[link_tree_node|#link_tree_node]]
data level: `domain`

* id
* [link_tree_id](#link_tree)
* depth
* [link_id](#link)

### [[link_trigger|#link_trigger]]
data level: `domain`

* id
* [link_id](#link)
* order
* [link_trigger_featurer_id](#featurer)
* link_trigger_params

### [[link_type|#link_type]]
data level: `system`

* id
    * OneToOne
    * ManyToOne
    * ManyToOneMandatory - when creating a twin of the backward_twin_class class, be sure to specify the link to the twin of the forward_twin_class_id class
    * ManyToMany

### [[link_validator|#link_validator]]
data level: `domain`

* id
* [link_id](#link)
* order
* [link_validator_featurer_id](#featurer)
* link_validator_params

### [[space|#space]]
data level: `operational`

all twins for which twin_class is marked as space = true must be in this table. For example, all twins projects in JIRA. Space allows you to set permission_schema and twinflow_schema for related twins. For example, there is a twin PRJ-12 (Hutkigrosh project). It belongs to the twin_class PRJ (projects), which has space = true. In the space table there will be a link to this twin. And it will be possible to bind rights and process schemes for it. Now if for twin_class = BUG a twin_link to twin_class = PRJ is created, and the link type is OneToManySpace, then all bug twins will have to be linked to some PRJ project. For them, the permission_schema and twinflow_schema of the specific project will apply, not the global ones.
* [twin_id](#twin) - every space is a twin, but not every twin is a space
* key* - key to generate additional in-space identifiers (to be stored in the twin_alias table). For example, if for PRJ-12 (_project HutkiGrosh_) you specify key = HUTKI here, then BUG-435 attached to this space will receive an additional identifier HUTKI-42 (like issues in JIRA projects). It is important to ensure the uniqueness of the key for business_account
* [permission_schema_id](#permission_schema)
* [twinflow_schema_id](#twinflow_schema)
* [twin_class_schema_id](#twin_class_schema)
* alias_counter
* domain_alias_counter - counter of the number of space twins included. Used to form alias inside space. Only incremented to avoid collisions
* business_account_alias_counter - counter of the number of space twins included. Used to form alias inside space. Only incremented to avoid collisions

### [[space_role|#space_role]]
data level: `operational`

there may be different roles for different twin_classes. For example, PROJECT in elpmee may have the `foreman`_ role, and PROJECT in ext-jira may have the `project-manager` or `QA` role
* id
* [twin_class_id](#twin_class) - so that for each class you can create your own roles and show a filtered list when assigned
* [business_account_id](#business_account) - null if the role is global for all business accounts
* key
* [name_i18n_id](#i18n)
* [description_i18n_id](#i18n)

### [[space_role_user|#space_role_user]]
data level: `operational`

* id
* [twin_id](#twin)
* [space_role_id](#space_role)
* [user_id](#user)
* [created_by_user_id](#user)
* created_at

### [[space_role_user_group|#space_role_user_group]]
data level: `operational`

* id
* [twin_id](#twin)
* [space_role_id](#space_role)
* [user_group_id](#user_group)
* [created_by_user_id](#user)
* created_at

### [[data_list|#data_list]]
data level: `domain`

common storage for all kinds of lists
* id
* name
* description
* updated_at
* [domain_id](#domain)
* key
* attribute_1_key
* attribute_2_key
* attribute_3_key
* attribute_4_key

### [[data_list_options|#data_list_options]]
data level: `domain`,`operational` where field `business_account_id` not null

* id
* [data_list_id](#data_list)
* option
* [option_i18n_id](#data_list_option_status)
* icon
* disabled
* attribute_1_value
* attribute_2_value
* attribute_3_value
* attribute_4_value
* [data_list_option_status_id](#data_list_option_status)
* [business_account_id](#business_account)

### [[data_list_option_status|#data_list_option_status]]
data level: `system`

* id

## Twin transitions

### [[twin_factory|#twin_factory]]
data level: `domain`

* id
* key
* [domain_id](#domain)
* [name_i18n_id](#i18n)
* [description_i18n_id](#i18n)

### [[twin_factory_condition|#twin_factory_condition]]
data level: `domain`

* id
* [twin_factory_condition_set_id](#twin_factory_condition_set)
* [conditioner_featurer_id](#featurer)
* conditioner_params
* invert
* active
* description

### [[twin_factory_condition_set|#twin_factory_condition_set]]
data level: `domain`

* id
* name
* description

### [[twin_factory_multiplier|#twin_factory_multiplier]]
data level: `domain`

* id
* [twin_factory_id](#twin_factory)
* [input_twin_class_id](#twin_class)
* [multiplier_featurer_id](#featurer)
* multiplier_params
* comment

### [[twin_factory_pipeline|#twin_factory_pipeline]]
data level: `domain`

* id
* [twin_factory_id](#twin_factory)
* [input_twin_class_id](#twin_class)
* [twin_factory_condition_set_id](#twin_factory_condition_set)
* twin_factory_condition_invert
* active
* [output_twin_status_id](#twin_status)
* [template_twin_id](#twin)
* [next_twin_factory_id](#twin_factory)
* description

### [[twin_factory_pipeline_step|#twin_factory_pipeline_step]]
data level: `domain`

* id
* [twin_factory_pipeline_id](#twin_factory_pipeline)
* order
* [twin_factory_condition_set_id](#twin_factory_condition_set)
* twin_factory_condition_invert
* active
* [filler_featurer_id](#featurer)
* filler_params
* comment
* optional

### [[twinflow|#twinflow]]
data level: `domain`

workflows through which the movement of twins is possible. There can be different twinflows for the same twin_class, but only one will be active and bound via twinflow_schema
* id
* [twin_class_id](#twin_class)
* name
* description
* created_at
* [created_by_user_id](#user)
* [initial_twin_status_id](#twin_status)

### [[twinflow_schema|#twinflow_schema]]
data level: `domain`

schemes for grouping processes. Allows you to share settings between spaces
* id
* [domain_id](#domain)
* [business_account_id](#business_account) - null if the schema is domain-wide
* name
* descrption
* [created_by_user_id](#user)
* created_at

### [[twinflow_schema_map|#twinflow_schema_map]]
data level: `domain`

* id
* [twinflow_schema_id](#twinflow_schema)
* [twin_class_id](#twin_class)
* [twinflow_id](#twinflow)

### [[twinflow_transition|#twinflow_transition]]
data level: `domain`

transitions between statuses within twinflow
* id
* [twinflow_id](#twinflow)
* [name_i18n_id](#i18n)
* [src_twin_status_id](#twin_status)
* [dst_twin_status_id](#twin_status)
* screen_id
* [permission_id](#permission) - if you need permission for transition
* created_at
* [created_by_user_id](#user)
* allow_comment
* allow_attachments
* allow_links
* [inbuilt_twin_factory_id](#twin_factory)
* [drafting_twin_factory_id](#twin_factory)
* [twinflow_transition_alias_id](#twinflow_transition_alias)


### [[twinflow_transition_alias|#twinflow_transition_alias]]
data level: `domain`

* id
* [domain_id](#domain)

### [[twinflow_transition_trigger|#twinflow_transition_trigger]]
data level: `domain`

* id
* [twinflow_transition_id](#twinflow_transition)
* order
* [transition_trigger_featurer_id](#featurer)
* transition_trigger_params

### [[twinflow_transition_validator|#twinflow_transition_validator]]
data level: `domain`

* id
* [twinflow_transition_id](#twinflow_transition)
* order
* [transition_validator_featurer_id](#featurer)
* transition_validator_params

## **UI**

### [[widget|#widget]]

a directory of widgets that can be used to display data on a twin. The logic for displaying the widget on the client is bound to key.
* id
* key (`DescriptionList, RichTextPanel, LinksTable`)
* name
* description
* [widget_data_grabber_featurer_id](#featurer)
* [widget_accessor_featurer_id](#featurer) - a **featurer** which is used to check if current widget accessible for given twin_class
* widget_accessor_params

### [[card|#card]]
card directory. When viewing twin, the user is shown a card with a set of widgets connected to it. Widgets are grouped into tabs for convenience.
* id
* logo
* [card_layout_id](#card_layout)
* key
* [name_i18b_id](#i18n)

### [[card_access|#card_access]]
* id
* [twin_class_id](#twin_class)
* order
* [card_id](#card)

### [[card_layout|#card_layout]]
for different channels (web, mobile) there will be different widget layout layouts. For example, on large web screens, widgets can be displayed in 3 columns, and on mobile phones - in one
* id
* [channel_id](#channel) (`mobile, web`)
* key (`OneColumn, TwoColumn, ThreeColumn, LeftSidebar, RightSidebar, TwoColumnFirstTabbed`)

### [[card_layout_position|#card_layout_position]]
* id
* [card_layout_id](#card_layout)
* key (FirstColumn, SecondColumn, ThirdColumn)

### [[card_override|#card_override]]
**override** pattern. When for a certain channel it is necessary to override part of the card_access settings. Override is useful when there are minor differences between web and mobile, for example only in card_layout.
* id
* [override_card_id](#card)
* [override_for_channel_id](#channel)
* override_eclipse - if card_tab needs to be completely hidden for some channel
* logo
* [name_i18n_id](#i18n)
* [card_layout_id](#card_layout)

### [[card_widget|#card_widget]]
widget settings on card
* id
* [card_tab_id](#card)
* [card_layout_position_id](#card_layout_position)
* in_position_order
* name
* color
* [widget_id](#widget)
* widget_data_grabber_params

### [[card_widget_override|#card_widget_override]]
**override** pattern. When for a certain channel it is necessary to override part of the view_widget settings. Override is useful if there are minor differences between web and mobile, for example, in the set of columns in a table widget
* id
* [override_card_widget_id](#card_widget)
* [override_for_channel_id](#channel)
* override_eclipse
* [card_layout_position_id](#card_layout_position)
* in_position_order
* name
* color
* widget_data_grabber_params

## Internationalization

### [[i18n|#i18n]]
data level: `domain`

* id
* name
* key
* [i18n_type_id](#i18n_type)

### [[i18n_locale|#i18n_locale]]
data level: `system`

* locale
* name
* active

### [[i18n_translation|#i18n_translation]]
data level: `domain`

* [i18n_id](#i18n)
* locale
* translation
* usage_counter

### [[i18n_translation_bin|#i18n_translation_bin]]
data level: `domain`

for storing binary translation data, such as pictures
* [i18n_id](#i18n)
* locale
* translation

### [[i18n_translation_style|#i18n_translation_style]]
data level: `domain`

* id
* [i18n_id](#i18n)
* locale
* start_index
* end_index
* color
* size
* link

### [[i18n_type|#i18n_type]]
data level: `system`

* id
* name

## Featurers

### [[featurer|#featurer]]
data level: `system`

* id
* [featurer_type_id](#featurer_type)
* class
* name
* description

### [[featurer_injections|#featurer_injections]]
data level: `system`

* id
* [injector_featurer_id](#featurer)
* injector_params
* description

### featurer_param
data level: `system`

* [featurer_id](#featurer)
* key
* [featurer_param_type_id](#featurer_param_type)
* injectable
* order
* name
* description

### [[featurer_param_type|#featurer_param_type]]
data level: `system`

* id
* regexp
* example
* description

### [[featurer_type|#featurer_type]]
data level: `system`

* id
* name
* description

## Permissions
Notes:
1. When creating a new twin_class, a new permission_group is automatically created and CRUDT (create/read/update/delete/transition) permissions in permission table. For example, if domain_owner creates twin_class=WORK permissions will be created: WORK_CREATE, WORK_READ, WORK_UPDATE, WORK_DELETE, WORK_TRANSITION
1. permission_group can be
    1. global level
    2. domain level
    3. twin_class/twin_transition level (basic CRUDT from the first example or SPRINT_RELEASE for example)

### [[permission|#permission]]
data level: `system`,`domain`

permission guide   
* id
* key `comment_add, comment_delete, tool_add, tool_read, work_delete, watcher_add, twin_field_edit`
* [permission_group_id](#permission_group) `comment, attachment, watcher, twin, twin_field`
* name
* description

### [[permission_group|#permission_group]]
data level: `system`,`domain`

* id `comment, attachment, tool, watcher, twin, twin_field`
* [domain_id](#domain) `elpmee, global, ext-jira`
* [twin_class_id](#twin_class) `none, work, project, tool`
* key
* name
* description

### [[permission_schema|#permission_schema]] 
data level: `domain`

schemes for grouping permissions. Allows you to share settings between spaces
* id
* [domain_id](#domain)
* [business_account_id](#business_account) - 0, если схема общая для домена
* name
* description
* created_at
* [created_by_user_id](#user)

### [[permission_schema_user|#permission_schema_user]]
data level: `operational`

linking users to rights within a schema
* id
* [permission_schema_id](#permission_schema)
* [permission_id](#permission)
* [user_id](#user)
* granted_at
* [granted_by_user_id](#user)

### [[permission_schema_user_group|#permission_schema_user_group]]
data level: `domain`,`operational`

linking user groups to rights within a schema
* id
* [permission_schema_id](#permission_schema)
* [permission_id](#permission)
* [user_group_id](#user_group)
* granted_at
* [granted_by_user_id](#user)

### [[permission_schema_space_roles|#permission_schema_space_roles]]
linking space-roles to rights within the scheme
* id
* [permission_schema_id](#permission_schema)
* [permission_id](#permission)
* [space_role_id](#space_role) `worker, developer, QA`
* granted_at
* [granted_by_user_id](#user)

### [[permission_schema_twin_role|#permission_schema_twin_role]]
linking twin-roles to rights within the scheme
* id
* [permission_schema_id](#permission_schema) - restriction schema
* [permission_id](#permission) - restriction name
* [twin_class_id](#twin_class) link to twin-class restricted with this permission
* [twin_role_id](#twin_role) - role for access to twins of selected twin-class
* [granted_by_user_id](#user)
* granted_at



## Others

### [[channel|#channel]]
data level: `system`

* id
* description

### [[error|#error]]
data level: `system`
* id
* code_local
* cole_external
* name
* description
* [client_msg_i18n_id](#i18n)



Welcome to the home_abroad_backoffice wiki!


# Queries
client = Client.find(17)

**-> Find the off_set_travel when the client has a delayed_travel_group for his language_stay (only one off_set : Aller ou Retour**
client.language_stays.first.specific_language_stay_travel.off_set_travel
**-> And the correspondence for the off_set_travel**
client.language_stays.first.specific_language_stay_travel.off_set_travel.correspondences

**-> Find the travel_group of the client**
client.language_stays.first.specific_language_stay_travel.travel_group

**-> Find all the travel_groups**
On the model : TravelGroup.all

**-> Find all the delayed_travel_groups**
SpecificLanguageStayTravel.where(nature: 'Voyage Groupe')
[same for independant_travels or individual_travels]
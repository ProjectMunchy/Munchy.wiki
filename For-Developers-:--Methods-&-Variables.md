# Munchy API

## Program Manager
1. (LINE 77) GetRecipeSaver() returns a RecipeSaver class that is deserialized from the .json save file. 

2. (LINE 94) GetStatisticManager() returns a StatisticsManager class that is deserialized from the .json save file.

3. (LINE 112) GetUse() returns an instance of UserClass that has properties that are in the user save file.

4. (LINE 136) InitFridge() initializes an instance of FridgeTemplate and assigns it to the user.

5. (LINE 143) SaveUser() handles saving the user to a .json file.

## FoodDef 
1. public string USName { get; set; }
2. public string BGName { get; set; }
3. public float Calories { get; set; }
4. public float Protein { get; set; }
5. public float Fat { get; set; }
6. public float Carbs { get; set; }
7. public float Sugars { get; set; }
8. public float Sodium { get; set; }
9. public float Amount { get; set; } - value is assigned before the item is added to the fridge.
10. public string USUOM { get; set; } - Unit of measure example(grams, ml, count).Count represents for example 1 ice cube.
11. public string BGUOM { get; set; } - same as USUOM but translated to bulgarian.
12. public float FoodDensity { get; set; } - 
13. public string IngrAmount { get; set; } - this property is used when adding food items to a list view.
14. public string ImageFileName { get; set; }  - currently not in use 
15. public List<float> SuggestedAmounts { get; set; } - A list that holds amounts that the user can fast add(holds maximum of 4 items)

## RecipeDef 
== NOTE == Units, Amount, BGIngredients and USIngredients **_MUST HAVE_** the **_SAME_** number of elements.
1. public string TypeOfFood { get; set; }
2. public string USName { get; set; }
3. public string BGName { get; set; }
4. public string USDirections { get; set; }
5. public string BGDirections { get; set; }
6. public string TimeToCook { get; set; }
7. public List<string> USIngredients { get; set; }
8. public List<string> BGIngredients { get; set; }
9. public List<float> Amounts { get; set; } - The ingredient amount for the recipe.
10. public List<string> TimeTags { get; set; } - shows what time of day the recipe is suitable for. 
11. public List<string> UserTags { get; set; } - the tags the show what users the recipe is suitable for.
12. public List <string> Units { get; set; } - the units of measurement used in the recipe.
13. public string ImageFile { get; set; } -  the name of the image ending in .jpg
14. public int RecipeIndex { get; set; } - This is the number that is used for sorting recipes.
15. public int Calories { get; set; }  - Total calories the recipe has.       
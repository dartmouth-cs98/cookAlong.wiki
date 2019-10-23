Recipe: {
 id, 
 dish_description,
 ingredients (name, amount, allergens),
 steps: list of step.id, 
 time,
 name, 
 tools, 
 techniques, 
 image_url,
 serving_size, 
 tags, 
 calories  
},

Step: {
 id,
 tool,
 description,
 instruction_video_url
},

User: {
 id,
 name, 
 dietary_restrictions,
 likes,
 dislikes,
 kitchen_tools, 
 favorite_recipes
}
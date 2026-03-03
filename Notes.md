# 3/03
1. Conditions limites: 
-> ajout de 2 Labels : BC et IC (TODO: pour l'instant que IC)
idée: le json fonctionnerait à l'identique avec des velocityu/v ... 
      la seule diff est que maintenant SceneObject ajoute un label à ces cellules
      ensuite -> update Project et advect pour tenir compte de ces nouvelles cellules




# # 25/02

``1. UpdateVelocity (Project.cpp)
 - avant on updatait de 1 à nx - 1 pour u et de 1 à ny - 1 pour v
 - si on passe à 1 -> nx et 1 -> ny on a une plus jolie simu pour un écoulement uniforme ET les valeurs de div sont bcp bcp plus petites (de 0.9 à 0.02 sur le cas uniform car on a plus un bord ou la vitesse est constamment laissée à 0 et ou la div peut s'emballer je crois 


 


``
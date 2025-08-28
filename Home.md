JSON config example:
```json
"EffectsPerRPC": 50,// Sending RPC in batches to minimize client lag. The fewer the number, the less lag, but more delay if there are a lot of effects
"Explosives": [
    {
        "explosiveClassname": "RGD5Grenade",// Classname of an explosive item or bullet
        "fragmentationPreset": {
            "Type": 0,// 0 - SPHERE, 1 - OPTIMIZEDSPHERE, 2 - ELLIPSOID, 3 - CONE
            "EllipsoidPower": 0.5,// How flat the ellipsoid is. 1 is a flat circle
            "EllipsoidDirectional": 0,// Makes it relative to the object's dimensions
            "ConeAngle": 45.0,// Angle of the cone in degrees
            "ConeVector": [// Directional vector in object space
                0.0,
                0.0,
                1.0
            ]
        },
        "fragmentAmount": 300,// Amount of fragments per explosion
        "maxDistance": 50.0,// Maximum distance for fragments
        "damageCoef": 1.0,// Base multiplier for fragment damage
        "useDamageCoefByDistance": 1,// If enabled, fragment damage decreases with distance (distance coefficient from 1 to 0, based on distance, using Quart easing) + damage coefficient
        "ammoType": "Bullet_ExplosionFragment",// Type of ammo used for fragments; defaults to Bullet_ExplosionFragment which is a copy of .45 ACP
        "createParticles": 1,// If particles should be created
        "minDistanceToSpawnParticles": 5.0,// Minimum distance to spawn particles
        "createSounds": 1,// If sounds should be created
        "minDistanceToSpawnSounds": 10.0,// Minimum distance to spawn sounds
        "offset": 0.15000000596046449,// Offset from the item's zero point or the point of contact in the case of projectiles. It's better to leave it at the default 
        "delay": 100// Explosion FX has a slight delay. This compensates for it (in milliseconds)
    }
]
"EnableDebug": 0
```
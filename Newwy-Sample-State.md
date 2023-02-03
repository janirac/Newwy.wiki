```javascript

{
    entities: {
        users: {
            1: {
                id: 1,
                email: mandalorian@starwars.com
            },

            2: {
                id: 2,
                email: johnwick@fight.com
            }
        },

        products: {
            3: {
                id: 3,
                name: chocolatePants,
                price: 17.99,
                description: pants that are chocolate
            },

            8: {
                id: 8,
                name: vanillaPants,
                price: 17.99,
                description: pants that are vanilla
            }
        },

        favoritesProduct: {
            5: {
                id: 5,
                userId: 2,
                productId: 1
            },

            11: {
                id: 11,
                userId: 6,
                productId: 18
            }
        }, 

        productReviews: {
            4: {
                id: 4,
                userId: 7,
                productId: 3,
                rating: 4
            },

            5: {
                id: 5,
                userId: 6,
                productId: 8,
                rating: 4
            }
        },

        cart: {
            4: {
                id: 4,
                userId: 7,
            },

            5: {
                id: 5,
                userId: 6,
            }
        },
        cart_items: {
            1: {
                id: 1
                product_id: 4,
                cart_Id: 7,
            },

            2: {
                id: 2
                product_id: 5,
                cart_Id: 6,
            }
        }
    },

    errors: {
        login: ["Invalid username/password", "Password length too short"],
        productReviews: ["Please sign in to leave a review"],
        favoritesProduct: ["Join or sign in to add items to your favorites"]
    },
    
    session: {signinUserId: 3}
}
    

```
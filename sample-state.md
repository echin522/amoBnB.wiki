```js

{
    entities: {
        listings: {
            1: {
                id: 1,
                title: "vents",
                description: "allows people to quickly and discretely travel between locations",
                location: "outer space",
                owner_id: "51"
            },
            2: {
                id: 2,
                title: "cozy cottage on mountainside",
                description: "perfect place for summer barbeque",
                location: "Himalayas",
                owner_id: "19"
            },
            3: {
                id: 3,
                title: "relaxing beach house",
                description: "wonderful sandy beaches",
                location: "Tattoine",
                owner_id: "66"
            },
        users: {
            19: {
                id: 19,
                username: "impasta",
                email: "loatesg@aerobicservice.com",
                location: "outer space",
            },
            51: {
                id: 51,
                username: "lmeowPogg",
                email: "anelix@eeothno.com",
                location: "India",
            },
            66: {
                id: 66,
                username: "skyjogger01",
                email: "ihatesand@courseandrough.com",
                location: "Mustafar",
            },
        reservations: {
            
        },
        reviews: {
            412: {
                id: 412,
                user_id: 18,
                listing_id: 3,
            }
        },
    }
    ui: {
        loading: true/false,
        modal: true/false,
    },
    errors: {
        login: ["Incorrect username/password combination"],
        chirpForm: ["Chirp body cannot be blank"],
    },
    session: { currentUserId: 42 }
}
```
# Anime model
```
_id: mongoose.Schema.Types.ObjectId,
name: { type: String, required: true},
description: { type: String, required: true },
category: { type: String, required: true },
episode_count: {type: Number, required: true},
animeImage: {type: String, required: false}
```

# User model
```
_id: mongoose.Schema.Types.ObjectId,
email: {
type: String,
required: true,
unique: true,
match: //RFC 2822 regex format
},
password: {type: String, required: true}
```
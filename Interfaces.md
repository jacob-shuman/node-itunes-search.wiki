### Interfaces

#### `ISearchOptions`

The structure for an options object required when calling the `searchItunes` function.

#### Members

#### **`term: string`**

The string query for the search request. For example if your looking for a particular song, using the format "ARTIST_NAME SONG_NAME" may return more accurate results.

#### **`country?: string`**

A 2 character string representing an ISO 3166 code.

For example, to specify "United States" use "US".

Please refer to the following URL for other country codes:
https://en.m.wikipedia.org/wiki/ISO_3166-1_alpha-2

#### **`media?: ItunesMedia`**

#### **`entity?: ItunesEntityMovie | ItunesEntityPodcast | ItunesEntityMusic | ItunesEntityMusicVideo | ItunesEntityAudioBook | ItunesEntityShortFilm | ItunesEntityTvShow | ItunesEntitySoftware | ItunesEntityEbook | ItunesEntityAll`**

#### **`limit?: number`**

#### **`lang?: "en_us" | "ja_jp"`**

#### **`extras?: {}`**

A JSON object containing any custom query properties to be included in the search.

This is useful when a property is missing from `ISearchOptions`.

#### **`toURI?: () => string`**

#### `ILookupOptions`

The structure for an options object required when calling the `lookupItunes` function.

#### **`keys: Array<string>`**

#### **`keyType: ItunesLookupType`**

#### **`entity?: ItunesEntityMovie | ItunesEntityPodcast | ItunesEntityMusic | ItunesEntityMusicVideo | ItunesEntityAudioBook | ItunesEntityShortFilm | ItunesEntityTvShow | ItunesEntitySoftware | ItunesEntityEbook | ItunesEntityAll`**

#### **`limit?: number`**

#### **`extras?: {}`**

A JSON object containing any custom query properties to be included in the search.

This is useful when a property is missing from `ILookupOptions`.

#### **`toURI?: () => string`**
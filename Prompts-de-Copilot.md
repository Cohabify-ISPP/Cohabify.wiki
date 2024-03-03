En esta página se registrarán los prompts de Copilot. El formato que se seguirá será el siguiente:

- #ID
- Fichero y lugar donde se ha usado
- Prompt usado

Donde “ID” corresponde al número siguiente al último que haya en el documento, y servirá para hacer referencias sobre este.

---

# 1

Archivo: frontend/src/components/houseAdvertisement/HouseAdvertisementDetails.vue

Prompt: quiero que este div al hacer click te lleve a /advertisements/houses/id cogiendo el id de advertisement

# 2

Archivo: frontend/src/components/houseAdvertisement/CreateHouse.vue

Prompt: <select id="tags" name="tags" v-model="tags" v-for="(tag, index) in tags" :key="index" class="form-select" size="3" multiple aria-label="Size 3 select example"> Esta bien?
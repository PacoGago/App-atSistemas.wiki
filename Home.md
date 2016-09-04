Welcome to the App-atSistemas wiki!

# Libro

### Crear un libro

**Ruta:** /book

**JSON:** Ejemplo:

{
     "isbn": "978-84-350-0895-2",
     "title": "El guardián entre el centeno",
     "author": "J.D Salinger"
}

### Borrar un libro

**Ruta:** /book
**JSON:**

{
  "id": 1,
  "isbn": "24563J",
  "title": "El guardian entre el centeno",
  "author": "J.D Salinger"
}

### Buscar un libro

**Ruta:** /book?title={título}&isbn={isbn}&page={número}&size={número <= 10}
**Ruta ejemplo:** /book?title=guard&isbn=978&page=0&size=3

### Modificar un libro

**Ruta:** /book
**JSON:**

{
  "id": 1,
  "isbn": "24563J",
  "title": "El guardián entre el centeno",
  "author": "J.D Salinger"
}

# Usuario

### Crear

**Ruta:** /user
**JSON:**
  {
    "dni": "79Z",
    "name": "José López Millán"
  }

### Borrar

**Ruta:** /user
**JSON:** 
{
  "id": 1,
  "dni": "79Z",
  "name": "José López Millán"
}

### Buscarlo

**Ruta:** /user
**JSON:** /user?dni={DNI}&name={nombre}&page=0&size=3

# Alquiler

### Crear

**Ruta:** /rent
**JSON:** 

  {
    "idUser": "1",
    "idBook": "1"
  }

### Borrar

**Ruta:** /rent/{idBook}

### Buscar

**Ruta:** /rent
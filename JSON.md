Categoría — POST / PUT

```
{
  "nombre": "Bebidas"
}
```

Producto — POST / PUT

```
{
  "nombre": "Café",
  "descripcion": "Café negro",
  "precio": 5000,
  "disponibilidad": true,
  "categoriaId": 1
}
```

Detalle del pedido — POST / PUT

```
{
  "pedidoId": 1,
  "productoId": 1,
  "cantidad": 2,
  "notas": "Sin azúcar"
}
```

Cancelar pedido — PATCH

```
{
  "motivo": "El cliente canceló el pedido"
}
```

Actualizar pedido — PUT

```
{
  "meseroId": 1,
  "cocinaId": 1
}
```

Estado del pedido — POST / PUT

```
{
  "nombre": "PENDIENTE"
}
```

Crear mesa — POST / PUT

```
{
  "numero": 1,
  "estado": "LIBRE"
}
```

Crear usuario MESERO — POST

```
{
  "nombre": "Ana Pérez",
  "correo": "ana@restaurante.com",
  "password": "Mesero123*"
}
```

Crear usuario COCINA — POST

```
{
  "nombre": "Carlos López",
  "correo": "cocina@restaurante.com",
  "password": "Cocina123*"
}
```

Crear usuario ADMINISTRADOR — POST

```
{
  "nombre": "Administrador",
  "correo": "admin@restaurante.com",
  "password": "Admin123*"
}
```

Actualizar usuario — PUT

```
{
  "nombre": "Ana Pérez",
  "correo": "ana@restaurante.com",
  "password": "Mesero123*"
}
```
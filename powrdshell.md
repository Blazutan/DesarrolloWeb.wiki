$ErrorActionPreference = "Stop"

# ============================================================
# POLIRESTAURANTE - PRUEBA COMPLETA DE LA API
# Ejecutar con la aplicacion Spring Boot iniciada.
# Configura el acceso a MySQL antes de ejecutar este script.
# Debes tener una cuenta ADMINISTRADOR existente.Categoría — POST / PUT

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
# ============================================================

$BaseUrl = "http://localhost:8080"
$Tag = Get-Date -Format "yyyyMMddHHmmss"

# ------------------------------------------------------------
# AUTENTICACION HTTP BASIC
# ------------------------------------------------------------

function New-BasicHeader {
    param(
        [string]$Email,
        [string]$Password
    )

    $Raw = "{0}:{1}" -f $Email, $Password
    $Bytes = [System.Text.Encoding]::UTF8.GetBytes($Raw)
    $Token = [Convert]::ToBase64String($Bytes)

    return @{
        Authorization = "Basic $Token"
        Accept        = "application/json"
    }
}

$AdminEmail = Read-Host "Correo de un administrador existente"
$SecurePassword = Read-Host "Contrasena del administrador" -AsSecureString
$Pointer = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($SecurePassword)

try {
    $AdminPassword = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($Pointer)
}
finally {
    [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($Pointer)
}

$script:BaseUrl = $BaseUrl
$script:HeadersByRole = @{
    ADMINISTRADOR = (New-BasicHeader -Email $AdminEmail -Password $AdminPassword)
}

# ------------------------------------------------------------
# FUNCION GENERAL PARA EJECUTAR PETICIONES REST
# ------------------------------------------------------------

function Invoke-Api {
    param(
        [Parameter(Mandatory)]
        [ValidateSet("GET", "POST", "PUT", "PATCH", "DELETE")]
        [string]$Method,

        [Parameter(Mandatory)]
        [string]$Path,

        [ValidateSet("ADMINISTRADOR", "MESERO", "COCINA")]
        [string]$Rol = "ADMINISTRADOR",

        [object]$Body
    )

    if (-not $script:HeadersByRole.ContainsKey($Rol)) {
        throw "No se ha configurado la autenticacion para el rol $Rol."
    }

    $FullUrl = $script:BaseUrl + $Path

    Write-Host "`n>>> $Method $FullUrl" -ForegroundColor Cyan

    $Params = @{
        Uri         = $FullUrl
        Method      = $Method
        Headers     = $script:HeadersByRole[$Rol]
        ErrorAction = "Stop"
    }

    if ($PSBoundParameters.ContainsKey("Body") -and $null -ne $Body) {
        $Params["ContentType"] = "application/json; charset=utf-8"
        $Params["Body"] = ConvertTo-Json -InputObject $Body -Depth 20 -Compress
    }

    try {
        $Response = Invoke-RestMethod @Params

        if ($null -ne $Response) {
            Write-Host (ConvertTo-Json -InputObject $Response -Depth 20)
        }

        return $Response
    }
    catch {
        Write-Host "ERROR: $($_.Exception.Message)" -ForegroundColor Red

        if ($_.ErrorDetails.Message) {
            Write-Host $_.ErrorDetails.Message -ForegroundColor Red
        }

        throw
    }
}

function Normalize-Text {
    param([string]$Value)

    if ([string]::IsNullOrWhiteSpace($Value)) {
        return ""
    }

    $Normalized = $Value.Normalize([System.Text.NormalizationForm]::FormD)
    $Normalized = [regex]::Replace($Normalized, '\p{Mn}', '')

    return $Normalized.Trim().ToUpperInvariant()
}

# ============================================================
# 1. ESTADOS DE PEDIDO NECESARIOS
# ============================================================

$EstadosNecesarios = @(
    "PENDIENTE",
    "EN PREPARACION",
    "LISTO",
    "ENTREGADO",
    "CANCELADO"
)

$Estados = Invoke-Api -Method GET -Path "/api/estados-pedido"

foreach ($NombreEstado in $EstadosNecesarios) {
    $Existe = $false

    foreach ($Estado in @($Estados)) {
        if (
            $null -ne $Estado -and
            (Normalize-Text $Estado.nombre) -eq (Normalize-Text $NombreEstado)
        ) {
            $Existe = $true
            break
        }
    }

    if (-not $Existe) {
        $null = Invoke-Api `
            -Method POST `
            -Path "/api/estados-pedido" `
            -Body @{
                nombre = $NombreEstado
            }

        $Estados = Invoke-Api -Method GET -Path "/api/estados-pedido"
    }
}

# ============================================================
# 2. CRUD DE ESTADO DE PEDIDO
# ============================================================

$EstadoTemporal = Invoke-Api `
    -Method POST `
    -Path "/api/estados-pedido" `
    -Body @{
        nombre = "ESTADO_TEMPORAL_$Tag"
    }

$EstadoTemporalId = $EstadoTemporal.id

$null = Invoke-Api `
    -Method GET `
    -Path "/api/estados-pedido/$EstadoTemporalId"

$null = Invoke-Api `
    -Method PUT `
    -Path "/api/estados-pedido/$EstadoTemporalId" `
    -Body @{
        nombre = "ESTADO_ACTUALIZADO_$Tag"
    }

$null = Invoke-Api `
    -Method GET `
    -Path "/api/estados-pedido/$EstadoTemporalId"

$null = Invoke-Api `
    -Method DELETE `
    -Path "/api/estados-pedido/$EstadoTemporalId"

# ============================================================
# 3. CRUD DE CATEGORIAS
# ============================================================

$CategoriaNombre = "CategoriaPostman_$Tag"
$CategoriaNombreActualizada = "CategoriaActualizada_$Tag"
$CategoriaTemporalNombre = "CategoriaTemporal_$Tag"

$Categoria = Invoke-Api `
    -Method POST `
    -Path "/api/categorias" `
    -Body @{
        nombre = $CategoriaNombre
    }

$CategoriaId = $Categoria.id

$null = Invoke-Api -Method GET -Path "/api/categorias"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/categorias/$CategoriaId"

$Categoria = Invoke-Api `
    -Method PUT `
    -Path "/api/categorias/$CategoriaId" `
    -Body @{
        nombre = $CategoriaNombreActualizada
    }

$null = Invoke-Api -Method GET -Path "/api/categorias"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/categorias/$CategoriaId"

$CategoriaTemporal = Invoke-Api `
    -Method POST `
    -Path "/api/categorias" `
    -Body @{
        nombre = $CategoriaTemporalNombre
    }

$CategoriaTemporalId = $CategoriaTemporal.id

$null = Invoke-Api `
    -Method GET `
    -Path "/api/categorias/$CategoriaTemporalId"

# ============================================================
# 4. CRUD DE PRODUCTOS
# ============================================================

$ProductoNombre = "ProductoPostman_$Tag"
$ProductoNombreActualizado = "ProductoActualizado_$Tag"
$ProductoTemporalNombre = "ProductoTemporal_$Tag"

$Producto = Invoke-Api `
    -Method POST `
    -Path "/api/productos" `
    -Body @{
        nombre        = $ProductoNombre
        descripcion   = "Producto de prueba desde PowerShell"
        precio        = 2500
        disponibilidad = $true
        categoriaId   = $CategoriaId
    }

$ProductoId = $Producto.id

$null = Invoke-Api -Method GET -Path "/api/productos"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/productos/$ProductoId"

$ProductoTemporal = Invoke-Api `
    -Method POST `
    -Path "/api/productos" `
    -Body @{
        nombre         = $ProductoTemporalNombre
        descripcion    = "Producto temporal para probar DELETE"
        precio         = 1000
        disponibilidad = $true
        categoriaId    = $CategoriaTemporalId
    }

$ProductoTemporalId = $ProductoTemporal.id

$null = Invoke-Api `
    -Method GET `
    -Path "/api/productos/$ProductoTemporalId"

# ============================================================
# 5. CREAR USUARIOS PARA PROBAR LOS TRES ROLES
# ============================================================

$MeseroCorreo = "mesero.$Tag@example.com"
$MeseroPassword = "Mesero123*"

$CocinaCorreo = "cocina.$Tag@example.com"
$CocinaPassword = "Cocina123*"

$AdminTemporalCorreo = "admin.temporal.$Tag@example.com"
$AdminTemporalPassword = "AdminTemporal123*"

$Mesero = Invoke-Api `
    -Method POST `
    -Path "/api/administracion/usuarios/MESERO" `
    -Body @{
        nombre   = "MeseroPostman_$Tag"
        correo   = $MeseroCorreo
        password = $MeseroPassword
    }

$MeseroId = $Mesero.id

$script:HeadersByRole["MESERO"] = (
    New-BasicHeader -Email $MeseroCorreo -Password $MeseroPassword
)

$Cocina = Invoke-Api `
    -Method POST `
    -Path "/api/administracion/usuarios/COCINA" `
    -Body @{
        nombre   = "CocinaPostman_$Tag"
        correo   = $CocinaCorreo
        password = $CocinaPassword
    }

$CocinaId = $Cocina.id

$script:HeadersByRole["COCINA"] = (
    New-BasicHeader -Email $CocinaCorreo -Password $CocinaPassword
)

$AdminTemporal = Invoke-Api `
    -Method POST `
    -Path "/api/administracion/usuarios/ADMINISTRADOR" `
    -Body @{
        nombre   = "AdminTemporal_$Tag"
        correo   = $AdminTemporalCorreo
        password = $AdminTemporalPassword
    }

$AdminTemporalId = $AdminTemporal.id

$null = Invoke-Api -Method GET -Path "/api/administracion/usuarios"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/administracion/usuarios/MESERO/$MeseroId"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/administracion/usuarios/COCINA/$CocinaId"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/administracion/usuarios/ADMINISTRADOR/$AdminTemporalId"

$null = Invoke-Api `
    -Method PUT `
    -Path "/api/administracion/usuarios/MESERO/$MeseroId" `
    -Body @{
        nombre   = "MeseroActualizado_$Tag"
        correo   = $MeseroCorreo
        password = ""
    }

$null = Invoke-Api `
    -Method PUT `
    -Path "/api/administracion/usuarios/COCINA/$CocinaId" `
    -Body @{
        nombre   = "CocinaActualizada_$Tag"
        correo   = $CocinaCorreo
        password = ""
    }

$null = Invoke-Api `
    -Method PUT `
    -Path "/api/administracion/usuarios/ADMINISTRADOR/$AdminTemporalId" `
    -Body @{
        nombre   = "AdminTemporalActualizado_$Tag"
        correo   = $AdminTemporalCorreo
        password = ""
    }

# ============================================================
# 6. CRUD DE MESAS
# ============================================================

$NumeroMesa = Get-Random -Minimum 10000 -Maximum 999999

$Mesa = Invoke-Api `
    -Method POST `
    -Path "/api/administracion/mesas" `
    -Body @{
        numero = $NumeroMesa
        estado = "LIBRE"
    }

$MesaId = $Mesa.id

$null = Invoke-Api -Method GET -Path "/api/administracion/mesas"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/administracion/mesas/$MesaId"

$null = Invoke-Api `
    -Method PUT `
    -Path "/api/administracion/mesas/$MesaId" `
    -Body @{
        numero = $NumeroMesa
        estado = "OCUPADA"
    }

$null = Invoke-Api `
    -Method PATCH `
    -Path "/api/administracion/mesas/$MesaId/estado?estado=LIBRE"

$null = Invoke-Api `
    -Method PATCH `
    -Path "/api/administracion/mesas/$MesaId/estado?estado=OCUPADA"

$null = Invoke-Api `
    -Method PATCH `
    -Path "/api/administracion/mesas/$MesaId/estado?estado=LIBRE"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/administracion/mesas/$MesaId"

# ============================================================
# 7. CREAR DOS PEDIDOS COMO MESERO
# ============================================================

$Pedido1 = Invoke-Api `
    -Method POST `
    -Path "/api/pedidos" `
    -Rol "MESERO"

$Pedido1Id = $Pedido1.id

$Pedido2 = Invoke-Api `
    -Method POST `
    -Path "/api/pedidos" `
    -Rol "MESERO"

$Pedido2Id = $Pedido2.id

# Consultar pedidos como administrador.
$null = Invoke-Api `
    -Method GET `
    -Path "/api/pedidos"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/pedidos/$Pedido1Id"

# Asociar el primer pedido con el mesero y cocina.
$null = Invoke-Api `
    -Method PUT `
    -Path "/api/pedidos/$Pedido1Id" `
    -Body @{
        meseroId = $MeseroId
        cocinaId = $CocinaId
    }

$null = Invoke-Api `
    -Method GET `
    -Path "/api/pedidos/$Pedido1Id"

# ============================================================
# 8. CRUD DE DETALLES DE PEDIDO
# ============================================================

$Detalle1 = Invoke-Api `
    -Method POST `
    -Path "/api/detalles-pedido" `
    -Rol "MESERO" `
    -Body @{
        pedidoId  = $Pedido1Id
        productoId = $ProductoId
        cantidad  = 2
        notas     = "Prueba inicial de Postman"
    }

$Detalle1Id = $Detalle1.id

$Detalle2 = Invoke-Api `
    -Method POST `
    -Path "/api/detalles-pedido" `
    -Rol "MESERO" `
    -Body @{
        pedidoId  = $Pedido2Id
        productoId = $ProductoId
        cantidad  = 1
        notas     = "Detalle temporal"
    }

$Detalle2Id = $Detalle2.id

$null = Invoke-Api `
    -Method GET `
    -Path "/api/detalles-pedido" `
    -Rol "MESERO"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/detalles-pedido/$Detalle1Id" `
    -Rol "MESERO"

# Cambiar el precio del producto.
$null = Invoke-Api `
    -Method PUT `
    -Path "/api/productos/$ProductoId" `
    -Body @{
        nombre         = $ProductoNombreActualizado
        descripcion    = "Producto actualizado desde PowerShell"
        precio         = 3000
        disponibilidad = $true
        categoriaId    = $CategoriaId
    }

$null = Invoke-Api `
    -Method GET `
    -Path "/api/productos/$ProductoId"

# Consultar el detalle para comprobar el precio unitario guardado.
$null = Invoke-Api `
    -Method GET `
    -Path "/api/detalles-pedido/$Detalle1Id" `
    -Rol "MESERO"

# Actualizar el detalle del pedido.
$null = Invoke-Api `
    -Method PUT `
    -Path "/api/detalles-pedido/$Detalle1Id" `
    -Rol "MESERO" `
    -Body @{
        pedidoId  = $Pedido1Id
        productoId = $ProductoId
        cantidad  = 3
        notas     = "Detalle actualizado"
    }

$null = Invoke-Api `
    -Method GET `
    -Path "/api/detalles-pedido/$Detalle1Id" `
    -Rol "MESERO"

# Eliminar el detalle temporal antes de cancelar el segundo pedido.
$null = Invoke-Api `
    -Method DELETE `
    -Path "/api/detalles-pedido/$Detalle2Id" `
    -Rol "MESERO"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/detalles-pedido" `
    -Rol "COCINA"

# ============================================================
# 9. CONSULTAR COLA DE COCINA Y CAMBIAR ESTADO DEL PEDIDO
# ============================================================

$null = Invoke-Api `
    -Method GET `
    -Path "/api/pedidos/cola/cocina" `
    -Rol "COCINA"

$null = Invoke-Api `
    -Method PATCH `
    -Path "/api/pedidos/$Pedido1Id/estado?estado=EN%20PREPARACION" `
    -Rol "COCINA"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/pedidos/$Pedido1Id" `
    -Rol "ADMINISTRADOR"

$null = Invoke-Api `
    -Method PATCH `
    -Path "/api/pedidos/$Pedido1Id/estado?estado=LISTO" `
    -Rol "COCINA"

# ============================================================
# 10. ALERTAS, CONFIRMACION Y ENTREGA
# ============================================================

$null = Invoke-Api `
    -Method GET `
    -Path "/api/pedidos/alertas" `
    -Rol "MESERO"

$null = Invoke-Api `
    -Method PATCH `
    -Path "/api/pedidos/$Pedido1Id/recibido" `
    -Rol "MESERO"

$null = Invoke-Api `
    -Method PATCH `
    -Path "/api/pedidos/$Pedido1Id/entrega" `
    -Rol "MESERO"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/pedidos/$Pedido1Id" `
    -Rol "ADMINISTRADOR"

# ============================================================
# 11. CANCELAR EL SEGUNDO PEDIDO CON MOTIVO
# ============================================================

$null = Invoke-Api `
    -Method PATCH `
    -Path "/api/pedidos/$Pedido2Id/cancelacion" `
    -Rol "MESERO" `
    -Body @{
        motivo = "Cancelacion de prueba desde PowerShell"
    }

$null = Invoke-Api `
    -Method GET `
    -Path "/api/pedidos/$Pedido2Id" `
    -Rol "ADMINISTRADOR"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/pedidos" `
    -Rol "ADMINISTRADOR"

# ============================================================
# 12. REPORTES DE VENTAS Y TIEMPOS
# ============================================================

$Desde = "2000-01-01"
$Hasta = (Get-Date).ToString("yyyy-MM-dd")

$null = Invoke-Api `
    -Method GET `
    -Path "/api/administracion/reportes/ventas?desde=$Desde&hasta=$Hasta"

$null = Invoke-Api `
    -Method GET `
    -Path "/api/administracion/reportes/tiempos?desde=$Desde&hasta=$Hasta"

# ============================================================
# 13. LIMPIEZA DE LOS DATOS DE PRUEBA
# Los reportes ya se consultaron antes de esta limpieza.
# ============================================================

# Eliminar primero el detalle del pedido entregado.
$null = Invoke-Api `
    -Method DELETE `
    -Path "/api/detalles-pedido/$Detalle1Id" `
    -Rol "MESERO"

# Eliminar pedidos sin detalles asociados.
$null = Invoke-Api `
    -Method DELETE `
    -Path "/api/pedidos/$Pedido2Id"

$null = Invoke-Api `
    -Method DELETE `
    -Path "/api/pedidos/$Pedido1Id"

# Eliminar productos antes de sus categorías.
$null = Invoke-Api `
    -Method DELETE `
    -Path "/api/productos/$ProductoTemporalId"

$null = Invoke-Api `
    -Method DELETE `
    -Path "/api/productos/$ProductoId"

$null = Invoke-Api `
    -Method DELETE `
    -Path "/api/categorias/$CategoriaTemporalId"

$null = Invoke-Api `
    -Method DELETE `
    -Path "/api/categorias/$CategoriaId"

# Eliminar la mesa creada para la prueba.
$null = Invoke-Api `
    -Method DELETE `
    -Path "/api/administracion/mesas/$MesaId"

# Eliminar los usuarios temporales después de borrar los pedidos.
$null = Invoke-Api `
    -Method DELETE `
    -Path "/api/administracion/usuarios/MESERO/$MeseroId"

$null = Invoke-Api `
    -Method DELETE `
    -Path "/api/administracion/usuarios/COCINA/$CocinaId"

$null = Invoke-Api `
    -Method DELETE `
    -Path "/api/administracion/usuarios/ADMINISTRADOR/$AdminTemporalId"

Write-Host "`nPRUEBAS COMPLETADAS Y DATOS TEMPORALES ELIMINADOS." -ForegroundColor Green
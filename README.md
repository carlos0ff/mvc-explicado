<p align="center">
  <img src="./assets/banner-mvc.png" alt="M • V • C: Model, View e Controller" width="100%">
</p>

# MVC explicado com um restaurante

O **MVC** (Model, View e Controller) é um padrão de arquitetura que separa a aplicação em três partes. Cada uma tem **uma única responsabilidade**. É a base de frameworks como Laravel, Rails, ASP.NET MVC e Spring MVC.

## A analogia

| Camada | No restaurante | No código |
|---|---|---|
| **Model** | 🍳 A cozinha | Dados e regras de negócio. Conversa com o banco de dados. |
| **View** | 🍽️ O prato servido | O que o usuário vê (HTML, templates). Só apresenta o que recebe. |
| **Controller** | 🤵 O garçom | Recebe o pedido (requisição), pede ao Model e entrega o resultado para a View. Coordena. |

## O caminho de uma requisição

```mermaid
sequenceDiagram
    actor U as Usuário
    participant C as Controller (garçom)
    participant M as Model (cozinha)
    participant V as View (prato)
    U->>C: 1. GET /produtos
    C->>M: 2. "me dá os produtos ativos"
    M-->>C: 3. dados do banco, já com as regras aplicadas
    C->>V: 4. entrega os dados
    V-->>U: 5. HTML pronto
```

## Exemplo em Laravel

**Rota**: chama o garçom certo.

```php
// routes/web.php
Route::get('/produtos', [ProdutoController::class, 'index']);
```

**Model**: a regra "só produtos ativos" mora aqui.

```php
// app/Models/Produto.php
class Produto extends Model
{
    public function scopeAtivos($query)
    {
        return $query->where('ativo', true);
    }
}
```

**Controller**: curto, só coordena.

```php
// app/Http/Controllers/ProdutoController.php
class ProdutoController extends Controller
{
    public function index()
    {
        $produtos = Produto::ativos()->get();

        return view('produtos.index', compact('produtos'));
    }
}
```

**View**: só mostra, sem consulta aqui dentro.

```blade
{{-- resources/views/produtos/index.blade.php --}}
<ul>
    @foreach ($produtos as $produto)
        <li>{{ $produto->nome }}</li>
    @endforeach
</ul>
```

## Regra de ouro

- ❌ **View não fala com o banco.** Nada de `DB::table(...)` dentro do Blade.
- ❌ **Model não monta HTML.**
- ❌ **Controller não tem regra de negócio.** Ela vai para o Model (ou para um Service).

## Por que usar

- **Manutenção:** quer mudar o layout? Mexe só na View.
- **Reaproveitamento:** o mesmo Model serve para o site, a API e o app.
- **Trabalho em equipe:** o front mexe na View e o back no Model, sem conflito.

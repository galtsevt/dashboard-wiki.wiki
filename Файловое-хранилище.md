## ImageStorage 
Каждое изображения имеет запись в таблице images, где хранятся данные к какой модели относится изображения и имя самого изображения.
Пример загрузки изображений:
```php 
public function uploadImage(News $news, UploadImageRequest $request, ImageStorage $storage): array
    {
        $data = $request->validated();
        $image = $storage->load($data['upload'], $news, 'editor');
        dd$image);
    }  
```
### Получение изображений:
Вы должны расширить вашу модель через `Kontur\FileStorage\App\Traits\HasImage`:
```php 
class News extends Model
{
    use HasFactory, HasImage;
}
```
Что сделает доступным методы images() и getImagesByGroup(). Метод images() реализует отношения hasMany с таблицей изображений. 
getImagesByGroup() в свою очередь выдает список изображений по наименованию группы указанной при загрузке изображения.
Если вы загружаете одно изображений укажите это
```php
getImagesByGroup()?->first()
```
 Не забудьте null safe оператор в случае если getImagesByGroup() ничего не вернет.

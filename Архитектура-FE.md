## 1. Без архитектуры

При таком подходе каталог исходного кода проекта содержит примерный "стандартный" набор директорий:

![image](https://github.com/chagins/FEAD/assets/46863533/aef17828-c00b-4d7d-822e-c25a3e62bdd2)

- `assets` - иконки, изображения, так же могут быть шрифты
- `components` - компоненты приложения, например React компоненты
- `helpers` - переиспользуемые ф-ии
- `hooks` - кастомные хуки (React)
- `pages` - страницы приложения
- `store` - стейт менеджер (Redux, Effector, MobX и тд)
- `theme` - настройки тем
- `types` - типы

Т.е. набор каталогов, который никак не регламентирован, может изменяться от проекта к проекту, позволяет только лишь сортировать файлы приложения без соблюдения каких-либо правил и требований.  

В большом проекте папка components может разрастись до большого количество модулей различной направленности (UI, фичи) с многочисленными неявными связями, которые усложняют поддержку, развитие и модификацию приложения.

Такая организация проекта не создает проблем лишь на небольших приложениях и маленьких командах.

![image](https://github.com/chagins/FEAD/assets/46863533/5f299d38-7434-484a-b53a-83055971596d)


## 2. Модульная архитектура

Проект с такой архитектурой объединяет в отдельные модули элементы из архитектуры первого пункта по принципу отношения к какой-то одной бизнес задаче.

![image](https://github.com/chagins/FEAD/assets/46863533/774fea46-82f1-4f5d-8b0a-1edd59297052)

- `pages` - страницы приложения
- `modules` - модули используют нижние слои и максимально изолируют внутри себя бизнес логику, API, имеют свой стейт и т.д. Например, модуль CommentList использует компонент comment и может быть представлен следующими элементами:

![image](https://github.com/chagins/FEAD/assets/46863533/a58646bd-0613-4a74-8043-b649b5464aa8)

Один такой модуль может содержать большое количество компонентов, но все они используются для глобального назначения модуля. Модуль должен содержать public api (index.ts) с реэкспортом выделенных компонентов, без доступа к "внутренностям".

- `components` - переиспользуемые  компоненты, использующие нижний слой UI, могут содержать минимальную бизнес логику (Comment, RatingCard, UserCard)
- `UI` - переиспользуемые UI компоненты без бизнес логики (button, spinner, tooltip)

Такая организация проекта в большинстве случаев лучше подхода в 1-ом пункте, позволяет внести хоть какую-то минимальную структуру проекта, но также подвержена проблемам при значительном разрастании количества элементов в модулях.

## 3. 🚀Feature-Sliced Design🚀

### 3.1 Обзор архитектуры 

[Страница проекта](https://feature-sliced.design/ru/)

![image](https://github.com/chagins/FEAD/assets/46863533/57972dc3-bea9-4862-8754-b3703baa80a0)

Архитектура FSD представлена слоями (layers), которые состоят из слайсов (slices), которые в свою очередь состоят из сегментов (segments).

<img src="https://github.com/chagins/FEAD/assets/46863533/3450cf5f-7ba7-4667-86dd-533a7b76aa1b" width="500" />

Слои стандартизированы и расположены вертикально. Модули на одном слое могут взаимодействовать лишь с модулями, находящимися на слоях строго ниже. На данный момент слоев шесть (снизу вверх):

- shared — переиспользуемый код, не имеющий отношения к специфике приложения/бизнеса.(например, UIKit, libs, API)
- entities (сущности) — бизнес-сущности.(например, User, Product, Order)
- features (фичи) — взаимодействия с пользователем, действия, которые несут бизнес-ценность для пользователя.(например, SendComment, AddToCart, UsersSearch)
- widgets (виджеты) — композиционный слой для соединения сущностей и фич в самостоятельные блоки(например, IssuesList, UserProfile).
- pages (страницы) — композиционный слой для сборки полноценных страниц из сущностей, фич и виджетов.

- app — настройки, стили и провайдеры для всего приложения.

Cлайсы разделяют слои по предметной области. Они группируют логически связанные модули, что облегчает навигацию по кодовой базе. Слайсы не могут использовать другие слайсы на том же слое, что обеспечивает высокий уровень связности при низком уровне зацепления.

Каждый слайс состоит из сегментов. Это маленькие модули, главная задача которых — разделить код внутри слайса по техническому назначению. Самые распространенные сегменты — ui, model (store, actions), api и lib (utils/hooks).

Ниже на схеме указаны примеры наименований элементов FSD (можно открыть изображение в новой вкладке для более детального просмотра )

![image](https://github.com/chagins/FEAD/assets/46863533/103cfa79-aaae-49fb-af7e-67f2c485a8ce)

Рассмотрим приложение разработанное с использованием данной архитектуры.

### 3.2 TodoApp

#### 3.2.1 Обзор приложения

На главной странице есть меню для входа/регистрации пользователя, перехода к списку задач, переключению темы.

![image](https://github.com/chagins/FEAD/assets/46863533/355a9a27-bb34-4570-82ba-1c0504ccbd9a)

Экран регистрации пользователя

![image](https://github.com/chagins/FEAD/assets/46863533/fe81207b-f793-4a48-895a-ec8fd53d6d37)

Экран входа

![image](https://github.com/chagins/FEAD/assets/46863533/71655f41-af97-4b0c-93e1-247a7919ef84)

Экран списка задач

![image](https://github.com/chagins/FEAD/assets/46863533/fced4a30-cd65-4c1a-9609-28aba649fad7)

Экран открытой задачи

![image](https://github.com/chagins/FEAD/assets/46863533/76459ad3-5cc1-4ffc-bfeb-cf7e20e9da00)

Активирована темная тема

![image](https://github.com/chagins/FEAD/assets/46863533/7e0229c1-731f-4a9d-b27e-988ada83c4b7)

#### 3.2.2 Разбор архитектуры

![image](https://github.com/chagins/FEAD/assets/46863533/d0285b1e-91a4-40d4-b567-eadbce76d04d)

`shared layer`
---

![image](https://github.com/chagins/FEAD/assets/46863533/634e6755-d930-43d7-b411-02c885a105bd)

В `shared` слое не выделяют слайсов, а только лишь сегменты, т.е. модули технического назначения без привязки к бизнес логике.

`shared\api`

В api сегменте расположен функционал для работы с API (происходит инициализация инстанса, созданы ф-ии для манипуляций с задачами tasks.ts и пользователями users.ts). А также определен публичный API в index.tx с реэкспортом типов и ф-й.

`shared\lib`

В lib сегменте расположено несколько ф-й - хелперов, а также типизированные хуки (useAppDispatch, useAppSelector) для redux-toolkit.

`shared\ui`

В ui сегменте определены переиспользуемые ui компоненты, в том числе лэйауты страниц и настройки темы.
Например, стилизованная router ссылка:

```typescript
import { Link } from 'react-router-dom';
import { styled } from '@mui/material/styles';
import { amber, deepOrange } from '@mui/material/colors';

export const StyledRouterLink = styled(Link)(({ theme }) => ({
  color: theme.palette.mode === 'dark' ? deepOrange[600] : amber[900],
  textDecoration: 'none',
  '&:hover': {
    textDecoration: 'underline',
  },
}));
```

`shared\config`

В config происходит инициализация констант через переменные окружения (идентификаторы БД, API URL) и режим темы оформления.

`entities layer`
---

![image](https://github.com/chagins/FEAD/assets/46863533/4e3ac0dc-3a10-4c4f-8af3-8e7d0f9bc5de)

Данные слой служит для определения бизнес сущностей приложения. В приложении выделены три слайса - сущности (логически связанных модуля): task, theme и user.

Рассмотрим task:

Слайс task служит для определения бизнес сущности "задача", с кот. пользователь выполняет манипуляции (просмотр, создание, удаление и тд). Этот слайс состоит из следующих сегментов:

- model сегмент описывает стейт задачи и связанные с ним ф-ии. Стейт описан с помощью reduxt-toolkit слайса и AsyncThunk`ов, которые используют api функции из слоя shared.

- lib сегмент содержит ф-ю для определения выводимой в зависимости от статуса задачи метки.

- ui сегмент содержит два компонента, с помощью которых может быть представлена задача: TaskCard (открытая карточка задачи) и TaskRow (задача как элемент списка). Данные компоненты сами по себе отображают лишь информацию по задаче, подгруженную из стейта, а под бизнес фичи есть слоты (пропсы). Т.е. итоговый компонент будет собран из скелета ui сущности и фичей со слоя features.

```typescript
export const TaskCard = ({
  data,
  titleAction, // слот для фичи
  firstCardAction, // слот для фичи
  secondCardAction, // слот для фичи
}: TTaskCardProps) => {
  return (
    <StyledCard>
      <CardHeader title={`Task #${data.id}`} action={titleAction} />
      <CardContent>
        <Typography>{data.title}</Typography>
      </CardContent>
      <CardActions className="cardActions">
        {firstCardAction}
        {secondCardAction}
      </CardActions>
    </StyledCard>
  );
};
```

`features layer`
---

![image](https://github.com/chagins/FEAD/assets/46863533/56062bf9-8712-44dd-990e-b18c96545e60)

На данном слое описаны модули - действия представляющие для пользователя бизнес ценность. Определены слайсы - фичи входа и регистрации пользователя сгруппированные в каталоге auth, переключение темы SwitchTheme и сгруппированные в каталоге tasks фичи для манипуляции с задачами: AddTask, DeleteTask, ToggleTask, FilterTasks.

Рассмотрим фичу ToggleTask. 

![image](https://github.com/chagins/FEAD/assets/46863533/dd3cec56-3156-4289-82dd-46e1e7cc2c6d)

Слайс ToggleTask содержит один сегмент UI с кодом компонента. Данная фича представляет для пользователя бизнес ценность, так как позовляет переключать статус задачи - открыта/закрыта.

```typescript
export const ToggleTask = ({ id, isCompleted, withStatus }: TToggleTaskProps) => {
  const dispatch = useAppDispatch();

  const onToggle = useCallback(() => {
    dispatch(taskModel.toggleTaskMutation(id));
  }, [dispatch, id]);

  const checkbox = <Checkbox onClick={onToggle} checked={isCompleted} />;
  const checkboxWithStatus = (
    <FormControlLabel control={checkbox} label={taskLib.getTaskStatus(isCompleted)} />
  );

  return withStatus ? checkboxWithStatus : checkbox;
};
```

`widgets layer`
---

![image](https://github.com/chagins/FEAD/assets/46863533/30bdfca2-b2f2-40aa-b452-93d8f19c6361)

На данном слое описываются полноценные самостоятельные блоки страницы. Состоит из слайсов AppLayout, NavigationList, TaskDetails, TasksList.

Рассмотрим TaskDetails

Виджет TaskDetails собирается из элементов нижестоящих слоев (features, entities, shared). В комментариях кода ниже описаны данные элементы.

```typescript
export const TaskDetails = () => {
 ...
  return (
    <StyledBox>
      {tasksStatus === 'pending' && <CircularProgress className="progress" />}
      {((!task && tasksStatus !== 'pending') || tasksStatus === 'rejected') && (
        <Alert severity="error">
          <AlertTitle>Error</AlertTitle>
          {tasksError}
        </Alert>
      )}
      {task && (
        <TaskCard // UI сегмент TaskCard сущности task
          data={task}
          titleAction={<StyledRouterLink to="/tasks">Back to list</StyledRouterLink>} // shared ui компонент StyledRouterLink 
          firstCardAction={<ToggleTask id={task.id} isCompleted={task.completed} withStatus />} // фича ToggleTask 
          secondCardAction={<DeleteTask id={task.id} redirectHref="/tasks" />} // фича DeleteTask 
        />
      )}
    </StyledBox>
  );
};
```

`pages layer`
---

![image](https://github.com/chagins/FEAD/assets/46863533/2aafe751-9aaa-4075-8268-cde3145e947b)

Слой состоит из слайсов - страниц. В index.ts файле описан роутинг.

``` typescript
export const Routing = () => {
  const user = useAppSelector(userModel.selectUser);
  const dispatch = useAppDispatch();

  useEffect(() => {
    dispatch(userModel.getUser());
  }, [dispatch]);

  return (
    <Routes>
      <Route path="/" element={<AppLayout />}>
        <Route index element={<HomePage />} />
        <Route path="/signIn" element={<SignInPage />} />
        <Route path="/signUp" element={<SignUpPage />} />
        <Route element={<ProtectedRoute isSignIn={user?.isLoggedIn || false} />}>
          <Route path="/tasks" element={<TasksListPage />} />
          <Route path="/tasks/:taskId" element={<TaskDetailsPage />} />
        </Route>
        <Route path="*" element={<Navigate to="/" replace />} />
      </Route>
    </Routes>
  );
};
```

`app layer`
---

![image](https://github.com/chagins/FEAD/assets/46863533/b1d8fb81-f60a-4fe0-9e6a-8166a3d4bba8)

В слое app описана общая инициализирующая логика приложения: провайдеры, стор с подключением слайсов сущностей, глобальные стили.

```typescript
const App = () => {
  return <Routing />;
};

export default withProviders(App);
```

---

Архитектура FSD позволяет четко декомпозировать frontend приложение на структурные группы элементов,  содержит свод правил и соглашений по организации кода, позволяет сделать проект понятным и структурированным, обеспечивает быстрый анбординг новых членов команды разработки, увеличивает гибкость и масштабируемость, особенно в условиях регулярных изменений бизнеса.


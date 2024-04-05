## 미리보기
* 캠핑장 이름 검색
* 캠핑장 필터링 검색
* 무한스크롤, 더이상 가져올 데이터 없을시 알림

<img src="https://github.com/CampingMate/CampingMate/assets/127173772/c6dbd9eb-7d36-4c73-9909-d14b93b626f8" width=30%> <img src="https://github.com/CampingMate/CampingMate/assets/127173772/4ae29a2a-a09f-495b-b0a8-f5011e31767e" width=30%> <img src="https://github.com/CampingMate/CampingMate/assets/127173772/e8c2a3ca-85f8-482c-8951-09d356698cca" width=30%>


## 코드 하이라이트
### [SearchActivity](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/search/SearchActivity.kt)
>Search 진입시 검색바를 통해 진입했는지, 카테고리를 통해 진입했는지 확인해준다.
```kotlin
temp = intent.getStringExtra("searchData")
setting(temp!!)
```
>만약 검색바를 통해 진입했다면 키보드와 포커스를 활성화시켜주고, 카테고리를 통해서 진입했다면 필터링 바텀시트에 해당 카테고리를 적용시킨 후 바텀시트를 노출시켜 준다.
```kotlin
when(temp){
    "검색바" -> {
        binding.searchView.requestFocus()
        val manager = getSystemService(AppCompatActivity.INPUT_METHOD_SERVICE) as InputMethodManager
        manager.showSoftInput(binding.searchView, InputMethodManager.SHOW_IMPLICIT)
        binding.searchView.post {
            if (!manager.isActive(binding.searchView)) {
                manager.showSoftInput(binding.searchView, InputMethodManager.SHOW_IMPLICIT)
            }
        }
    }
    "글램핑", "일반야영장", "자동차야영장", "카라반" -> {
        when(temp){
            "글램핑" -> binding.chipGlamping.isChecked = true
            "일반야영장" -> binding.chipBase.isChecked = true
            "자동차야영장" -> binding.chipCar.isChecked = true
            "카라반" -> binding.chipCaravan.isChecked = true
        }
        behavior.state = BottomSheetBehavior.STATE_EXPANDED
    }
}
```
>캠핑장 이름검색시 엔터 클릭시 로딩 애니메이션과 함께 사용자가 입력한 텍스트를 searchText에 저장하고 해당 내용을 viewModel의 setUpparameter에 함께 넘겨줘서 api를 통한 캠핑장 검색을 시작한다.
```kotlin
binding.searchView.setOnQueryTextListener(object : SearchView.OnQueryTextListener {
    override fun onQueryTextSubmit(query: String?): Boolean {
        // 엔터 키가 눌렸을 때 호출되는 콜백
        loadingAnimation.visibility = View.VISIBLE
        val searchText = binding.searchView.query.toString()
        viewModel.setUpParameter(searchText)
        binding.root.hideKeyboard()
        searchView.clearFocus()
        val drawable = ContextCompat.getDrawable(this@SearchActivity, R.drawable.ic_filter)
        ivSetting.setImageDrawable(drawable)
        for (chipId in chipIds) {
            val chip = root.findViewById<Chip>(chipId)
            chip.isChecked = false
        }
        return true
    }

    override fun onQueryTextChange(newText: String?): Boolean {
        // 검색어가 변경될 때마다 호출되는 콜백
        // newText에 변경된 검색어가 전달됩니다.
        return true
    }
})
```
### [SearchViewModel](https://github.com/CampingMate/CampingMate/blob/dev/app/src/main/java/com/brandon/campingmate/presentation/search/SearchViewModel.kt)
>만약 searchText가 비어있다면 비어있는 리스트를 반환해주고 값이 들어있다면 api호출 형식에 맞게 데이터를 불러와 해당 캠핑장의 contentId값을 불러와 저장해준다. 저장된 id값들은 callKeywordData함수에 파라미터로 넣어 firestore에서 해당 id와 일치하는 캠핑장들을 가져와준다.
```kotlin
fun setUpParameter(text: String) {
    if(text.isBlank()){
        _keyword.value = mutableListOf()
    } else{
        val authKey = BuildConfig.camp_data_key
        communicateNetWork(
            hashMapOf(
                "numOfRows" to "25",
                "pageNo" to "1",
                "MobileOS" to "AND",
                "MobileApp" to "CampingMate",
                "serviceKey" to authKey,
                "_type" to "json",
                "keyword" to text
            )
        )
    }
}

fun communicateNetWork(param: HashMap<String, String>?) {
    viewModelScope.launch {
        val responseData = param?.let { NetWorkClient.imageNetWork.getSearch(it) }
        val items = responseData?.response?.searchBody?.searchItems?.item
        val contentIds = mutableListOf<String>()
        if (items != null) {
            for (item in items) {
                val myContentId = item.contentId.toString()
                if (myContentId != null) {
                    contentIds.add(myContentId)
                }
            }
            Log.d("checkList", "${contentIds}")
        }
        if (contentIds.isNotEmpty()) {
            callKeywordData(contentIds)
        } else{
            _keyword.value = mutableListOf()
        }
    }
}
```
>데이터를 불러오는 방식은 캠핑장 이름검색, 또는 필터링 검색 2가지 경우가 있다. 이를 구분시켜주기 위해서 이름검색시에는 isKeyword값을 true로, 필터검색시에는 isFilter를 true로 설정해주고있다. activatedChips리스트 안에는 현재 활성화되어있는 칩들의 목록이 들어있고, 이 값들을 camps콜렉션안에서 whereIn조건을 사용해서 중복 필터링 시켜 가져오고있다.
5개씩 나눠서 가져오고있고 5개중 가장 마지막 데이터를 lastVisible변수에 저장해주고있다.
```kotlin
private var baseQuery: Query = db.collection("camps")
var isKeyword: Boolean = false
var isFilter: Boolean = false
...
fun callData() {
    isKeyword = false
    isFilter = true
    var result = baseQuery

    for (chip in activatedChips) {
        when (chip) {
            "글램핑" -> result = result.whereIn("induty1", listOf("글램핑"))
            "일반야영" -> result = result.whereIn("induty2", listOf("일반야영장"))
             ...
        }
    }

    result.limit(5)
        .get()
        .addOnSuccessListener { documents ->
            val newCampList = mutableListOf<CampEntity>()
            for (document in documents) {
                val camp = document.toObject(CampEntity::class.java)
                newCampList.add(camp)
            }
            _myList.value = newCampList
            if (documents.size() > 0) {
                lastVisible = documents.documents[documents.size() - 1]
            } else {
                lastVisible = null
            }
        }
        .addOnFailureListener { exception ->
        }
}
```
>lastVisible변수에 저장된 가장 마지막 데이터를 기준으로 다음 데이터를 5개씩 무한으로 불러오고있다. viewModel이 아닌 Activity에서 리사이클러뷰의 스크롤 위치를 파악해 사용자가 가장 마지막 데이터를 보게된다면 무한스크롤 코드가 동작된다. 연속해서 같은 값이 가져와지지 않게 하기위해 isLoadingData변수를 만들어줬다.
lastVisible변수에 값이 들어있다면 필터링된 내용에서 해당 데이터 다음부터 5개의 데이터를 계속해서 가져와준다.
만약 더이상 가져올 데이터가 없다면 lastVisible변수에 null값을 할당해 아무 데이터도 가져오지 않는다.
```kotlin
var isLoadingData: Boolean = false
...
fun loadMoreData() {
    if (isLoadingData) {
        return
    }
    isLoadingData = true
    if (lastVisible != null) {
        for (chip in activatedChips) {
            when (chip) {
                "글램핑" ->result = result.whereIn("induty1", listOf("글램핑"))
                "일반야영" -> result = result.whereIn("induty2", listOf("일반야영장"))
                ...
            }
        }
        val next = result
            .startAfter(lastVisible!!)
            .limit(5)

        next.get()
            .addOnSuccessListener { nextDocuments ->
                val newCampList = mutableListOf<CampEntity>()
                for (document in nextDocuments) {
                    val camp = document.toObject(CampEntity::class.java)
                    newCampList.add(camp)
                }

                val currentList = _myList.value ?: mutableListOf()
                currentList.addAll(newCampList)
                _myList.value = currentList
                if (nextDocuments.size() > 0) {
                    lastVisible = nextDocuments.documents[nextDocuments.size() - 1]
                } else {
                    lastVisible = null
                    displayNoMoreData()
                }
                isLoadingData = false
            }
            .addOnFailureListener { exception ->
                isLoadingData = false
            }
    }
}
```
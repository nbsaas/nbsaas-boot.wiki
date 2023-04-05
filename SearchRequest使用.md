

`
@Data
public class TopicSearchRequest extends TenantPageRequest {

    //用户
    @Search(name = "creator.id", operator = Filter.Operator.eq)
    private Long creator;


    @Search(name = "creator.name", operator = Filter.Operator.like)
    private String creatorName;

    @Search(name = "storeState", operator = Filter.Operator.eq)
    private StoreState storeState;

    @Search(name = "topicType", operator = Filter.Operator.eq)
    private TopicType topicType;

    @Search(name = "topicCatalog.id", operator = Filter.Operator.eq)
    private Integer topicCatalog;

}

`
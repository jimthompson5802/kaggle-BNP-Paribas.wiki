Level 1 features are the predicted probabilities for Class_1 claim.  Generating these features required partitioning the Kaggle training data set into mutually exclusive sets to avoid over-fitting brought on by using the same instances of training data for both Level 0 and Level 1 models.

For this competition a 5-fold partition of the Kaggle training data was used to create Level 1 features.  This approach is illustrated by [Faron's reply in this forum posting](https://www.kaggle.com/forums/f/208/getting-started/t/18153/stacking/103381).

 trainFolds <- function(this.fold) {
    # prepare data for training
    test.data <- PREPARE.MODEL.DATA(train.raw[this.fold,])
    test.data$ID <- train.raw[this.fold,ID]
    
    train.data <- PREPARE.MODEL.DATA(train.raw[-this.fold,])
    
    
    if (FRACTION.TRAIN.DATA != 1 ) {
        # extract subset for inital training
        set.seed(29)
        idx <- createDataPartition(train.data$response,p=FRACTION.TRAIN.DATA,list=FALSE)
        train.data$predictors <- train.data$predictors[idx,]
        train.data$response <- train.data$response[idx]
    }
    
    set.seed(825)
    time.data <- system.time(mdl.fit <- do.call(train,c(list(x=train.data$predictors,
                                                             y=train.data$response),
                                                        CARET.TRAIN.PARMS,
                                                        MODEL.SPECIFIC.PARMS,
                                                        CARET.TRAIN.OTHER.PARMS)))
    time.data
    
    
    pred.probs <- predict(mdl.fit,newdata = test.data$predictors,type = "prob")
    
    score <- logLossEval(pred.probs[,"Class_1"],test.data$response)
    score
    
    ans <- list(score=score,
                level1.features=data.frame(ID=test.data$ID,pred.probs,response=test.data$response))
    
    return(ans)
    
}
# train the model
Sys.time()

time.data <- system.time(ll <- llply(data.folds,trainFolds,.parallel = TRUE))

time.data
# stopCluster(cl)

fold.scores <- unlist(lapply(ll,function(x){x$score}))
level1.features <- do.call(rbind,lapply(ll,function(x){x$level1.features}))



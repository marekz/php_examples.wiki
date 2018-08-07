> public function editAction($id, Request $request)
>     {
>         $em = $this->getDoctrine()->getManager();
>         $eventBanner = $em->getRepository('CoreBundle:EventBanner')->find($id);

>         if (!$eventBanner) {
>             throw $this->createNotFoundException('Unable to find EventBanner entity.');
>         }

>         $tmpFile = $eventBanner->getFile();
>         $tmpHash = $eventBanner->getFileHash();

>         $eventBanner->setFile(new UploadedFile($this->container->getParameter('UploadDir_absolute_path').'/media/'.$eventBanner->getFile(), $eventBanner->getFile()));
>         $editForm = $this->createForm(new EventBannerType(), $eventBanner);
>         $deleteForm = $this->createDeleteForm($id);
>         $editForm->handleRequest($request);

>         if($editForm->isSubmitted() && $editForm->isValid()){

>             $file = $eventBanner->getFile();

>             if($file) {
>                 $fileHash = md5(uniqid());
>                 $fileName = $fileHash.'.'.$file->guessExtension();
>                 $file->move(
>                     $this->container->getParameter('UploadDir_absolute_path').'/media',
>                     $fileName
>                 );
>                 $eventBanner->setFileHash($fileHash);
>                 $eventBanner->setFile($fileName);
>             } else {
>                 $eventBanner->setFileHash($tmpHash);
>                 $eventBanner->setFile($tmpFile);
>             }

>             $em->persist($eventBanner);
>             $em->flush();

>             return $this->redirect($this->generateUrl(
>                 'eventbanner'
>             ));
>         }